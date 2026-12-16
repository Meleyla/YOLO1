# ¿Qué modelo YOLO mide mejor la tusa de maíz?

**Autora:** Meleyla Soroe Torres

Comparación de 120 modelos YOLO (v8/v11 × n/s/m/l/x × 3 repeticiones × 20/50/100/150 épocas) contra la medición con vernier de 30 tusas (T101–T130).

- `index.html`: la página publicada (notebook ejecutado y exportado).
- `analisis.ipynb`: código fuente en Python con las 4 secciones.
- `datos/`: `medidas_reales.csv` y `predicciones/*.xlsx` (rutas relativas).
- `metricas_modelos.csv`: métricas de los 120 modelos (descargable).

## Reproducir
```
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace analisis.ipynb
jupyter nbconvert --to html --template lab analisis.ipynb --output index
```
