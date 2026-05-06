# README — Entrega Prueba Técnica Propiedata

## Estructura del repositorio

```
├── data/
│   ├── listings_plataforma_A.csv
│   ├── listings_plataforma_B.csv
│   └── listings_plataforma_C.csv
├── notebooks/
│   ├── 01_limpieza.ipynb
│   └── 02_modelado.ipynb
├── output/
│   └── dataset_unificado.parquet
├── PROPUESTA.md
├── README_ENTREGA.md
└── requirements_entrega.txt
```

---

## Requisitos previos

- Python 3.11+
- Git

---

## Instalación

```bash
# 1. clonar el repositorio
git clone <https://github.com/Mauro1642/prueba-tecnica-ds-propiedata>
cd <prueba-tecnica-ds-propiedata>

# 2. crear entorno virtual
python -m venv .venv

# 3. activar entorno virtual
source .venv/bin/activate        # Linux/Mac
.venv\Scripts\activate           # Windows

# 4. instalar dependencias
pip install -r requirements_entrega.txt
```

---

## Reproducir resultados

### Paso 1 — Limpieza y unificación de datos

Abrir y correr de punta a punta:

```
notebooks/01_limpieza.ipynb
```

**Output generado:** `output/dataset_unificado.parquet`

**Tiempo estimado:** ~2 minutos

---

### Paso 2 — Modelado

Abrir y correr de punta a punta:

```
notebooks/02_modelado.ipynb
```

**Requiere:** `output/dataset_unificado.parquet` generado en el paso anterior.

**Tiempo estimado:** ~10 minutos (incluye búsqueda de hiperparámetros)


## Decisiones relevantes

| Decisión | Justificación |
|---|---|
| Tipo de cambio USD/ARS fijo en $1500 | Aproximación pragmática dado que no se dispone del TC histórico por fecha |
| Outliers filtrados | Conservador para no eliminar propiedades legítimas en segmento premium |
| expensas descartada | 83% de missings, no aporta valor al modelo |
| Random Fores como modelo final | R^2 cercano a 0.8 y con gran interpretabilidad, manejo nativo de missings y categóricas, ya en el stack actual |

---

## Limitaciones conocidas

- El matching inter-plataforma no está resuelto — el dataset puede contener el mismo inmueble varias veces desde distintas fuentes.
- El tipo de cambio fijo no contempla variación temporal ni inflación entre fechas de publicación.
- El modelo subestima en el segmento premium (>$2M ARS) por subrepresentación en el dataset.