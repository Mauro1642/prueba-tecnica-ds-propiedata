# PROPUESTA TÉCNICA — Propiedata

---

## 4.1 Matching de inmuebles únicos

 Sin resolver el problema de matching, el dataset de entrenamiento tiene registros duplicados que sesgan el modelo y las métricas de performance podrían ser artificialmente buenas. Por lo que resolver dicho problema es altamente recomendable, a continuación menciono una propuesta posible para dicha resolución.

### Propuesta

El matching se aborda en dos etapas:

**Etapa 1 — Intra-plataforma:** Esta ya fue resuelta en el pipeline de limpieza, se consideraron duplicadas instancias con el mismo "id_aviso" y se eliminaron las de fecha más antigua, con el riesgo de que hayan instancias incluso con la misma fecha de carga.

**Etapa 2 — Inter-plataforma:** Se propone un enfoque de bloques + scoring:

- **Bloques:** Comparar instancia por instancia podría ser altamente costoso y difícil de escalar, por lo que se decide agrupar por bloques de cercanía geográfica y tipo de vivienda, haciendo comparaciones únicamente entre bloques.
- **Features de similaridad:** Podemos medir la similitud entre distintas instancias viendo la distancia geográfica entre coordenadas, diferencia porcentual de precio, diferencia de superficie, coincidencia de ambientes/dormitorios/baños, similitud de texto en título/descripción.
- **Modelo de decisión:** Podemos utilizar un modelo de decisión para determinar si dos instancias son iguales utilizando features de similaridad previamente mencionados.
- **Métricas de evaluación:** Precision, Recall y F1 sobre un conjunto de pares etiquetados manualmente (o mediante un LLM). En este caso es recomendado priorizar una precisión alta para evitar que se consideren iguales instancias distintas.

Idealmente esto podría tomar de 2 a 3 semanas, 1 semana para la generación de pares candidatos y features, 1 semana para etiquetado manual y entrenamiento, 1 semana para integrarlo al pipeline. Por otro lado, el etiquetado manual puede ser muy costoso y sujeto a error humano por lo que se podría contemplar utilizar un modelo de lenguaje (LLM)
---

## 4.2 Arquitectura de tablas


El pipeline actual mezcla el output del scraping con el dataset de entrenamiento sin capas intermedias claras. Esto dificulta la trazabilidad, el debugging y el reentrenamiento selectivo.

### Propuesta

Se propone una arquitectura de tres capas inspirada en el patrón medallion:

```
┌─────────────────────────────────────────────────────────┐
│  CAPA DE BRONZE                                     │
│  scraping_raw_{plataforma}_{fecha}                      │
│  Output directo del scraper, sin transformaciones.      │
│  Append-only. Nunca se modifica.                        │
└────────────────────────┬────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────┐
│  CAPA DE SILVER                                    │
│  listings_clean_{plataforma}_{fecha}                    │
│  Datos limpios, homogeneizados y deduplicados           │
│  por plataforma. Schema unificado.                      │
└────────────────────────┬────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────┐
│  CAPA GOLD                                              │
│  dataset_entrenamiento_{version}                        │
│  Dataset unificado, con matching resuelto,              │
│  features de modelado calculadas y listo para train.    │
│                                                         │
│  listings_ui_{fecha}                                    │
│  Vista optimizada para el servicio de inferencia,       │
│  con features precalculadas para predicción online.     │
└─────────────────────────────────────────────────────────┘
```

**Criterios de versionado:**
- Capa raw: particionada por plataforma y fecha de scraping.
- Capa gold: versionada con hash del pipeline + fecha, permitiendo reproducir cualquier dataset histórico.
- Cada dataset de entrenamiento referencia explícitamente qué versión del pipeline y qué rango de fechas de scraping utilizó.


### Riesgos
- Costo de almacenamiento de la capa raw si el volumen de scraping es alto.

---

## 4.3 Modelado avanzado para R²=0.8

Los modelos de XGBoost y Random Forest alcanzan un $R^2$ de aproximadamente 0.79. Algunas mejoras sobre los features generarian que alcanzen un valor de 0.8 fácilmente, en especial en features espaciales. Por otro lado, segmentar según tipo de viviendas y rango de precios podría generar una mejora en la performance de los modelos, en particular se propone la siguiente propuesta.

### Propuesta

**1. Segmentación por tipo de inmueble**
Entrenar modelos separados para departamentos, PHs y casas. La relación entre superficie y precio es distinta en cada segmento, y un modelo único no captura bien esas diferencias. Sin embargo, dicha segmentación podría generar que algunos segmentos queden con pocos datos, como los de inmuebles de mayor precio.

**2. Features geoespaciales adicionales**
- Distancia a estaciones de subte (datos abiertos GCBA).
- Distancia a accesos de autopista.
- Requieren procesar información geoespacial adicional por lo que debería readaptarse el pipeline de limpieza.

**3. Validación temporal**
Utilizar la fecha de publicación para realizar el split, de esta forma es posible entrenar en publicaciones anteriores a cierta fecha y evaluar en las posteriores.

**4. Modelos Complejos de Deep Learning**
Experimentar con modelos de redes neuronales como arquitecturas LSTM y Transformers, sin embargo estos pueden ser muy costosos y se perdería mucha interpretabilidad la cuál es clave en este tipo de negocios. 

Esta propuesta demandaría alrededor de 2 semanas priorizando el punto 1 y 2 que es de esperar que generen más impacto.

---

## 4.4 MLOps / CI-CD

El pipeline actual no tiene tracking sistemático de experimentos ni despliegue automatizado. Esto hace imposible comparar runs históricos, reproducir resultados o detectar degradación del modelo en producción. A continuación se propone una propuesta para resolver este frente.

### Propuesta

**Stack mínimo viable (2-3 semanas)**

- **MLflow Tracking:** logging de parámetros, métricas y artefactos en cada experimento.
- **MLflow Model Registry:** registro de modelos con estados `Staging` → `Production`. La promoción requiere que el modelo candidato supere al modelo en producción en R² y RMSE sobre un holdout fijo.
- **GitHub Actions:** CI que corre tests unitarios y verifica que el pipeline de limpieza y el de inferencia corren sin errores en cada push a main.
- **Reentrenamiento periódico:** DAG en Airflow que corre semanalmente, entrena con datos nuevos y registra el modelo en MLflow. La promoción a producción es manual en esta etapa.

**Stack ideal (2-3 meses adicionales)**

- **Evidently AI:** monitoreo automático de data drift y concept drift. Genera reporte comparando la distribución de features del modelo en producción vs el dataset de entrenamiento.
- **Alertas automáticas:** si el drift supera un umbral o el R² en producción cae más de X puntos, se dispara un reentrenamiento automático.
- **Docker + FastAPI:** modelo empaquetado como servicio REST, deployado en contenedor para garantizar reproducibilidad entre ambientes.
- **Promoción automática:** si el modelo candidato supera al de producción en todas las métricas objetivo, se promueve sin intervención manual.

Un producto mínimo demandaría unas 2-3 semanas pero es posible generar un producto mas sofisticado y automático en un período mas largo. Por otro lado, la promoción automática requiere un holdout fijo y estable que represente bien la distribución real.

---

## Priorización general: plan de 1 mes

Si tuviese 1 mes atacaría los frentes en este orden:

| Semana | Frente | Justificación |
|---|---|---|
| 1 | **Arquitectura de tablas** | Fundación que habilita todo lo demás. Sin capas claras, cualquier mejora es frágil. Bajo riesgo y alto impacto estructural. |
| 2 | **Modelado avanzado** | Más features geoespaciales + segmentación tienen el mayor impacto esperado en R² con costo razonable. Es el objetivo de negocio más urgente. |
| 3 | **MLOps mínimo viable** | MLflow + GitHub Actions + reentrenamiento periódico. Con el modelo mejorado, necesitamos poder trackearlo y desplegarlo de forma reproducible. |
| 4 | **Matching inter-plataforma** | Es el frente más complejo y requiere etiquetado manual. Se deja para último porque el impacto en el modelo es indirecto y el esfuerzo es alto. |

El matching se deja último no porque sea poco importante, sino porque su implementación incorrecta puede degradar el dataset. Con más tiempo y datos etiquetados es el frente con mayor potencial de mejora a largo plazo.