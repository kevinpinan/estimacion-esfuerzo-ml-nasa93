
# Estimación del esfuerzo de software con aprendizaje automático (NASA93)

Código del trabajo de titulación **"Modelo de predicción del esfuerzo de desarrollo de software mediante aprendizaje automático"**, Ingeniería en Software, UTEG.

**Autores:** Aldo Carpio y Kevin Pinanjota  
**Tutor:** MSc. Angel Figueroa

## Descripción

Se compara la estimación del esfuerzo (meses-persona) de **COCOMO intermedio** (Boehm, 1981) con cinco algoritmos de aprendizaje automático: regresión lineal múltiple, SVR, árbol de decisión, bosque aleatorio y XGBoost. Se usan los 93 proyectos del conjunto público **NASA93**.

- Variables de entrada: tamaño en KLOC, modo de desarrollo y los 15 multiplicadores de COCOMO, en logaritmo natural.
- Validación cruzada anidada: 10 particiones externas para medir el error y 5 internas para el Grid Search, con `KFold(shuffle=True, random_state=42)`.
- Escalado dentro de un `Pipeline`, ajustado solo con los datos de entrenamiento de cada partición.
- Métricas: MAE, MMRE, MdMRE y PRED(25).
- Contraste: prueba de rangos con signo de Wilcoxon (bilateral) sobre el MRE pareado de cada modelo frente a COCOMO, con ajuste de Holm.

## Archivos

| Archivo | Contenido |
|---|---|
| `01_carga_exploracion_cocomo.ipynb` | Carga y verificación de NASA93, análisis exploratorio y línea base COCOMO |
| `02_modelos_ml_vs_cocomo.ipynb` | Entrenamiento de los cinco modelos, tabla comparativa, prueba de Wilcoxon e importancia de variables |
| `nasa93.arff` | Conjunto de datos NASA93 |
| `predicciones_por_proyecto.csv` | Predicciones fuera de muestra de cada proyecto (esfuerzo real, COCOMO, cinco modelos y partición externa) |
| `versiones.txt` | Versiones exactas de Python y de las librerías |

## Cómo ejecutar

1. Abre [Google Colab](https://colab.research.google.com/) y sube el cuaderno desde **Archivo → Subir cuaderno**.
2. Ejecuta todas las celdas desde **Entorno de ejecución → Ejecutar todas**. Cada cuaderno descarga `nasa93.arff` automáticamente.
3. Ejecuta primero `01` y después `02`. La sección 6 del cuaderno 02 tarda unos minutos.
4. El cuaderno 02 guarda los resultados en la carpeta `resultados/`.

## Versiones

Python 3.13.18 · pandas 2.2.3 · NumPy 2.4.6 · scikit-learn 1.6.1 · XGBoost 3.4.1 · SciPy 1.16.3 · Matplotlib 3.10.0 · joblib 1.6.0

Con otras versiones de scikit-learn, el bosque aleatorio puede dar valores ligeramente distintos.

## Resultados principales

| Modelo | MAE (meses-persona) | MMRE (%) | MdMRE (%) | PRED(25) (%) |
|---|---|---|---|---|
| SVR | 240,20 | 58,35 | 21,76 | 54,84 |
| COCOMO intermedio | 433,60 | 59,50 | 25,93 | 48,39 |
| Regresión lineal múltiple | 238,01 | 62,81 | 25,10 | 49,46 |
| Bosque aleatorio | 329,84 | 63,88 | 33,57 | 38,71 |
| XGBoost | 336,19 | 77,32 | 30,06 | 44,09 |
| Árbol de decisión | 396,35 | 154,57 | 47,12 | 23,66 |

- El SVR superó a COCOMO en las cuatro métricas, aunque la regresión lineal tuvo el MAE más bajo.
- La prueba de Wilcoxon entre el SVR y COCOMO dio W = 1949, n = 93, r = 0,094, p = 0,3648 y p ajustado por Holm = 0,7296. Como p ≥ 0,05, **no se rechaza H0**. La ventaja del SVR es descriptiva y no es estadísticamente significativa.
- El tamaño (KLOC) es la variable con mayor importancia: 78,4 %, medida por reducción de impureza (MDI) en el bosque aleatorio.

## Fuente de los datos

NASA93, del repositorio PROMISE (Sayyad Shirabad, J., y Menzies, T. J., 2005). Se descargó de:  
https://raw.githubusercontent.com/timm/ourmine/master/our/arffs/effest/nasa93.arff

El conjunto de datos pertenece a su fuente original. La licencia de este repositorio cubre solo el código.
