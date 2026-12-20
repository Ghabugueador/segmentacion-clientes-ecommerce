# Segmentación de clientes de un e-commerce · Aprendizaje No Supervisado

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ghabugueador/segmentacion-clientes-ecommerce/blob/main/Tarea2_Aprendizaje_No_Supervisado.ipynb)

Tarea complementaria de **Aprendizaje No Supervisado** para la asignatura **Base de Conocimiento**
(Ingeniería de Software, 7.º semestre, ESPOCH · Facultad de Informática y Electrónica).

| | |
|---|---|
| **Estudiante** | José Gabriel Sancho Saritama (código 7372) |
| **Docente** | Isaac Torres |
| **Fecha** | Diciembre de 2026 |
| **Informe** | [Informe_Tarea2_Aprendizaje_No_Supervisado_Sancho.pdf](informe/Informe_Tarea2_Aprendizaje_No_Supervisado_Sancho.pdf) (6 páginas) |

## Problema

Una plataforma de comercio electrónico nunca ha segmentado a sus clientes: no existen etiquetas.
Construí un dataset propio y coherente de **600 clientes**, descubrí los segmentos naturales con
**K-Means**, detecté clientes anómalos con **DBSCAN** y traduje los resultados a estrategias de marketing.

## Cómo ejecutarlo

**Opción 1: Google Colab (recomendada).** Pulsa el botón *Abrir en Colab* y luego
*Entorno de ejecución → Ejecutar todas*. No necesita archivos externos: el notebook genera el dataset.

**Opción 2: local.**

```bash
git clone https://github.com/Ghabugueador/segmentacion-clientes-ecommerce.git
cd segmentacion-clientes-ecommerce
pip install -r requirements.txt
jupyter notebook Tarea2_Aprendizaje_No_Supervisado.ipynb
```

La ejecución completa tarda menos de un minuto. Todo usa `SEMILLA = 17` (mi número de lista),
así que los resultados son reproducibles.

## Estructura del repositorio

```
├── Tarea2_Aprendizaje_No_Supervisado.ipynb   # notebook principal, comentado y ya ejecutado
├── data/
│   ├── clientes_ecommerce_raw.csv            # dataset crudo (con 10 errores de captura)
│   ├── clientes_ecommerce_limpio.csv         # dataset tras el EDA (el que usan los modelos)
│   ├── clientes_segmentados.csv              # + columnas cluster, segmento y resultado de DBSCAN
│   └── arquetipos_generacion.csv             # clave de validación (nunca entra al modelo)
├── informe/                                  # informe de la tarea en PDF (6 páginas)
├── figuras/                                  # todos los gráficos en PNG
├── resultados/                               # tablas de métricas en CSV
├── requirements.txt
└── README.md
```

## Contenido del notebook

1. **Creación del dataset**: 5 arquetipos coherentes con correlaciones internas (cópula gaussiana), 10 % de clientes híbridos, 12 clientes anómalos y 10 errores de captura.
2. **Análisis exploratorio**: valores imposibles (reglas de dominio + imputación KNN), extremos con la regla de Tukey 3·IQR (*capping*), pair plot y justificación estadística de la estandarización.
3. **K-Means**: método del codo y Silhouette para k = 2 a 12, modelo final, heatmap de centroides en escala original y PCA a 2 componentes.
4. **DBSCAN**: gráfico de k-distancias, 6 combinaciones de `eps` y `min_samples`, anomalías en el espacio PCA y comparación con K-Means.
5. **Caracterización**: medias por segmento, nombres de negocio justificados con estadísticas y estrategias de marketing.
6. **Preguntas técnicas**: K-Means sin estandarizar frente a estandarizado, estabilidad bootstrap del k y validación con la clave de generación.

## Arquetipos del dataset

| Arquetipo | Clientes | Rasgos que lo definen |
|---|---|---|
| Cazador de ofertas | 150 | 82 % de compras con descuento, ticket ≈ 28 USD, abandono ≈ 50 % |
| Cliente premium | 90 | Ticket ≈ 175 USD, 10 % con descuento, pocas devoluciones y abandonos |
| Comprador leal frecuente | 120 | 10 compras al mes, 11 categorías, ≈ 20 reseñas, compra cada pocos días |
| Cliente dormido | 130 | ≈ 185 días sin comprar, casi no navega |
| Explorador indeciso | 98 | 20 h de navegación semanal, abandono ≈ 82 %, devuelve seguido |
| Anómalos (4 tipos) | 12 | Fraude por devoluciones, bot o *scraper*, reseñador o *influencer*, cuenta corporativa |

Los arquetipos **no son perfectamente separables**: el 4.1 % de los clientes queda más cerca del centro de otro arquetipo.

## Resultados

**Elección de k (k = 5).** El codo se aplana después de k = 5 (las caídas pasan de 23-29 % a menos de 8 %) y el Silhouette desempata.

| Métrica | k = 4 | **k = 5** | k = 6 |
|---|---|---|---|
| Silhouette (mayor = mejor) | 0.399 | **0.428** | 0.388 |
| Davies-Bouldin (menor = mejor) | 0.955 | **0.900** | 1.162 |
| Calinski-Harabasz (mayor = mejor) | 340.1 | **374.0** | 333.3 |
| Estabilidad bootstrap (ARI medio) | 0.991 | **0.989** | 0.918 |

**Segmentos encontrados por K-Means**

| Cluster | Segmento | Clientes | Rasgos principales | Estrategia |
|---|---|---|---|---|
| 0 | VIP de Alto Valor | 95 (15.8 %) | Ticket 175 USD, 11 % con descuento, 17 % de abandono | Programa VIP sin descuentos masivos |
| 1 | Leal Hiperactivo | 131 (21.8 %) | 9.7 compras al mes, 10.5 categorías, 19.9 reseñas | Membresía, referidos y paquetes |
| 2 | Dormido en Riesgo | 125 (20.8 %) | 178 días sin comprar, 1.1 compras al mes, 2.3 h de navegación | Campaña de reactivación (*win-back*) |
| 3 | Explorador Indeciso | 103 (17.2 %) | 19.5 h de navegación, 81 % de abandono, 2.9 devoluciones | Recuperar carritos y dar confianza |
| 4 | Cazador de Ofertas | 146 (24.3 %) | 81 % de compras con descuento, ticket 30 USD | Ofertas con monto mínimo de compra |

**DBSCAN** (`eps = 1.4`, `min_samples = 18`): 5 grupos que coinciden con los de K-Means (ARI = 0.973)
y **90 clientes como ruido (15 %)**, entre ellos los **12 anómalos inyectados (100 %)**. K-Means los había
metido dentro de segmentos normales.

**¿Por qué estandarizar?** Sin escalar, *días desde la última compra* y *ticket promedio* concentran el 98 %
de la varianza y K-Means solo corta por esas dos variables.

| Modelo | Silhouette en su espacio | Silhouette en espacio estandarizado | ARI frente a los arquetipos |
|---|---|---|---|
| K-Means sin estandarizar | 0.450 | 0.203 | 0.468 |
| **K-Means estandarizado** | **0.428** | **0.428** | **0.882** |

**PCA**: las 2 primeras componentes explican el **66.7 %** de la varianza.

## Figuras principales

![Heatmap de centroides](figuras/05_heatmap_centroides.png)

![K-Means frente a DBSCAN en el espacio PCA](figuras/10_kmeans_vs_dbscan.png)

## Herramientas

Python 3 · NumPy · pandas · SciPy · scikit-learn · matplotlib · seaborn.
Resultados obtenidos con numpy 2.5, pandas 3.0, scipy 1.18, scikit-learn 1.9, matplotlib 3.11 y seaborn 0.13. Verificado también con las versiones actuales de Google Colab (Python 3.13, numpy 2.4, pandas 2.2, scipy 1.16, scikit-learn 1.6, matplotlib 3.10): ejecuta sin errores y produce exactamente los mismos resultados.
