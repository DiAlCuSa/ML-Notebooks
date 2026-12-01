# 🤖 MLIntro: Machine Learning desde cero, con notebooks interactivos

Curso práctico de **Machine Learning en español**: 10 notebooks con teoría, código desde cero con NumPy, scikit-learn y
**widgets interactivos** (sliders, menús) para *ver* cómo se comporta cada algoritmo, más un ejemplo práctico con datos
reales. Todos los datasets vienen incluidos en scikit-learn, salvo el del notebook 11, que se descarga de UCI. Puedes
abrir cada notebook en Colab con un clic.

---

## 📚 Contenido

| # | Notebook | Temas | Lo interactivo 🎛️ | Colab |
|---|---|---|---|---|
| 01 | [Regresión lineal](notebooks/01_Regresion_lineal.ipynb) | Modelo, MSE, ecuación normal, gradient descent, $R^2$ | Ajusta la recta a mano; explora el *learning rate* | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DiAlCuSa/MLIntro/blob/main/notebooks/01_Regresion_lineal.ipynb) |
| 02 | [Regresión logística](notebooks/02_Regresion_logistica.ipynb) | Sigmoide, log-loss, frontera de decisión, umbral | Mira al modelo aprender época por época; diagnóstico de cáncer con umbral móvil | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DiAlCuSa/MLIntro/blob/main/notebooks/02_Regresion_logistica.ipynb) |
| 03 | [K-Vecinos (KNN)](notebooks/03_KNN_vecinos_cercanos.ipynb) | Distancias, votación, escalado, dígitos | Mueve un punto y mira a sus vecinos votar; *k* vs overfitting | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DiAlCuSa/MLIntro/blob/main/notebooks/03_KNN_vecinos_cercanos.ipynb) |
| 04 | [Árboles y Random Forest](notebooks/04_Arboles_y_Random_Forest.ipynb) | Gini, entropía, bagging, importancia de variables, boosting | Busca el mejor corte; haz crecer un árbol y un bosque | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DiAlCuSa/MLIntro/blob/main/notebooks/04_Arboles_y_Random_Forest.ipynb) |
| 05 | [SVM](notebooks/05_SVM_maquinas_de_soporte.ipynb) | Margen máximo, vectores de soporte, kernels, C y gamma | Gira datos en 3D para ver el truco del kernel; explorador de kernels | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DiAlCuSa/MLIntro/blob/main/notebooks/05_SVM_maquinas_de_soporte.ipynb) |
| 06 | [Clustering](notebooks/06_Clustering_KMeans_y_mas.ipynb) | K-Means, codo, silueta, DBSCAN, jerárquico | K-Means paso a paso; **comprime una foto** a *k* colores | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DiAlCuSa/MLIntro/blob/main/notebooks/06_Clustering_KMeans_y_mas.ipynb) |
| 07 | [PCA](notebooks/07_PCA_reduccion_de_dimensionalidad.ipynb) | Varianza, eigenvectores, compresión, t-SNE | Gira una línea para encontrar la 1ª componente; reconstruye una foto | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DiAlCuSa/MLIntro/blob/main/notebooks/07_PCA_reduccion_de_dimensionalidad.ipynb) |
| 08 | [Sesgo, varianza y regularización](notebooks/08_Sesgo_varianza_y_regularizacion.ipynb) | Overfitting, curvas de validación y aprendizaje, Ridge, Lasso | Sube el grado del polinomio; ve el sesgo y la varianza con 30 modelos | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DiAlCuSa/MLIntro/blob/main/notebooks/08_Sesgo_varianza_y_regularizacion.ipynb) |
| 09 | [Métricas y validación](notebooks/09_Metricas_y_validacion.ipynb) | Matriz de confusión, ROC, PR, K-Fold, data leakage | Detector de fraude con umbral y **costos en $**; visualizador de K-Fold | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DiAlCuSa/MLIntro/blob/main/notebooks/09_Metricas_y_validacion.ipynb) |
| 10 | [Redes neuronales desde cero](notebooks/10_Redes_neuronales_desde_cero.ipynb) | Neurona, activaciones, XOR, backpropagation, MLP | Mira a una red resolver una espiral; diseña tu propia red | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DiAlCuSa/MLIntro/blob/main/notebooks/10_Redes_neuronales_desde_cero.ipynb) |
| 11 | [Ejemplo: validación de un modelo](notebooks/11_Validacion_de_modelo.ipynb) | Caso real (Parkinson): baseline, métricas, `Pipeline`, `GridSearchCV` | Ejemplo práctico para repasar el notebook 09 | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DiAlCuSa/MLIntro/blob/main/notebooks/11_Validacion_de_modelo.ipynb) |

**Ruta sugerida:** 01 → 02 → 08 → 09 → 11 (fundamentos y validación) y luego 03 → 04 → 05 → 10 (más modelos supervisados)
y 06 → 07 (no supervisado). Cada notebook se puede seguir por separado y termina con un resumen y ejercicios.

---

## 🚀 Cómo usarlos

**Opción 1 — Google Colab (recomendado, no instalas nada):** haz clic en el botón *Open in Colab* de la tabla.

**Opción 2 — Local:**

```bash
git clone https://github.com/DiAlCuSa/MLIntro.git
cd MLIntro
python -m venv .venv && source .venv/bin/activate   # en Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

> Los sliders necesitan `ipywidgets`. En VS Code funcionan con la extensión de Jupyter.

---

# 📖 Teoría: guía de bolsillo de Machine Learning

## 1. ¿Qué es Machine Learning?

> *"Un programa aprende de la experiencia E respecto a una tarea T y una medida de desempeño P si su desempeño en T,
> medido por P, mejora con la experiencia E."* (Tom Mitchell, 1997)

En la programación tradicional escribimos **reglas** y el programa produce **respuestas**. En Machine Learning damos
**datos y respuestas** y el algoritmo encuentra las **reglas**.

```
Programación clásica:   datos + reglas      →  respuestas
Machine Learning:       datos + respuestas  →  reglas (modelo)
```

## 2. Tipos de aprendizaje

| Tipo | ¿Tiene etiquetas? | Tareas | Ejemplos | Notebooks |
|---|---|---|---|---|
| **Supervisado** | Sí | **Regresión** (predecir un número), **clasificación** (predecir una categoría) | Precio de una casa, spam / no spam | 01–05, 08–11 |
| **No supervisado** | No | Clustering, reducción de dimensionalidad, detección de anomalías | Segmentar clientes, comprimir imágenes | 06, 07 |
| **Por refuerzo** | Recompensas | Aprender una política de acciones | Juegos, robótica | — |

También existen el **semi-supervisado** (pocas etiquetas) y el **auto-supervisado** (las etiquetas salen de los propios
datos; así se entrenan los grandes modelos de lenguaje).

## 3. Vocabulario esencial

| Término | Significado |
|---|---|
| **Feature / variable / atributo** ($x$) | Una columna de entrada (edad, ingreso, píxel…) |
| **Target / etiqueta** ($y$) | Lo que queremos predecir |
| **Muestra / instancia** | Una fila de datos |
| **Modelo** ($\hat f$) | Función que mapea $x \to \hat y$ |
| **Parámetros** | Lo que el modelo aprende de los datos (pesos $w$, sesgo $b$) |
| **Hiperparámetros** | Lo que **tú** eliges antes de entrenar ($k$ en KNN, profundidad de un árbol, $C$ en SVM, learning rate) |
| **Función de costo / pérdida** | Mide qué tan mal predice el modelo; entrenar = minimizarla |
| **Entrenamiento (fit)** | Ajustar los parámetros con datos |
| **Inferencia (predict)** | Usar el modelo con datos nuevos |
| **Generalización** | Qué tan bien funciona con datos que **nunca vio** |

## 4. El flujo de trabajo de un proyecto de ML

1. **Definir el problema**: ¿regresión o clasificación? ¿qué métrica importa al negocio?
2. **Obtener y explorar los datos** (EDA): distribuciones, valores faltantes, correlaciones, desbalance.
3. **Separar train / test** *antes* de cualquier otra cosa.
4. **Preprocesar**: imputar faltantes, codificar categorías, escalar variables, todo dentro de un `Pipeline`.
5. **Baseline**: un modelo tonto (`DummyClassifier`, promedio) para tener contra qué compararse.
6. **Entrenar varios modelos** y compararlos con **validación cruzada**.
7. **Ajustar hiperparámetros** (`GridSearchCV`, `RandomizedSearchCV`).
8. **Evaluar una sola vez en test.**
9. **Interpretar, comunicar y desplegar**, y monitorear en producción.

## 5. Cómo aprende un modelo: optimización

Casi todo modelo se entrena **minimizando una función de costo** $J(\theta)$. La herramienta universal es el
**descenso por gradiente**:

$$\theta \leftarrow \theta - \alpha \, \nabla_\theta J(\theta)$$

- $\alpha$ es el **learning rate**: si es muy pequeño, el entrenamiento es lentísimo; si es muy grande, diverge.
- **Batch GD** usa todos los datos por paso; **SGD** usa uno; **mini-batch** usa un grupo (lo estándar en deep learning).
- Optimizadores modernos como **Adam** adaptan el learning rate para cada parámetro.

Funciones de costo comunes:

| Problema | Costo | Fórmula |
|---|---|---|
| Regresión | MSE | $\frac{1}{n}\sum (y_i - \hat y_i)^2$ |
| Regresión robusta | MAE | $\frac{1}{n}\sum \lvert y_i - \hat y_i \rvert$ |
| Clasificación | Log-loss (entropía cruzada) | $-\frac{1}{n}\sum [y\log p + (1-y)\log(1-p)]$ |
| SVM | Hinge | $\max(0,\, 1 - y \cdot f(x))$ |

## 6. Los algoritmos de este repo

### 📈 Regresión lineal (01)
$\hat y = w^\top x + b$. Minimiza el MSE. Tiene solución cerrada (ecuación normal $\theta = (X^\top X)^{-1}X^\top y$) o se
entrena con gradient descent. Es interpretable: cada $w_j$ indica cuánto cambia $\hat y$ al aumentar $x_j$ en una unidad.

### 🧪 Regresión logística (02)
$P(y=1 \mid x) = \sigma(w^\top x + b)$ con $\sigma(z) = \frac{1}{1+e^{-z}}$. Minimiza la log-loss. Su frontera de
decisión es lineal. Da **probabilidades**, y el **umbral** para decidir la clase es una decisión de negocio.

### 👯 K-Vecinos más cercanos (03)
No aprende parámetros: guarda los datos y predice por **votación** de los $k$ vecinos más cercanos. $k$ pequeño da
overfitting y $k$ grande da underfitting. **Siempre escala** las variables, porque usa distancias.

### 🌳 Árboles de decisión y ensambles (04)
Particionan el espacio con preguntas sí/no que maximizan la pureza (**Gini** $= 1-\sum p_k^2$ o **entropía**
$= -\sum p_k \log p_k$). Son interpretables, pero un solo árbol tiene alta varianza.
- **Random Forest** = muchos árboles con *bootstrap* y subconjuntos aleatorios de variables, que luego votan. Así baja la varianza.
- **Gradient Boosting** (XGBoost, LightGBM) = árboles en secuencia, cada uno corrige los errores del anterior. Así baja el sesgo.

### ⚔️ Máquinas de soporte vectorial (05)
Buscan el hiperplano con **margen máximo**. $C$ controla la tolerancia a errores. El **truco del kernel**
($K(x, x') = \phi(x)^\top\phi(x')$) permite fronteras no lineales sin calcular $\phi$. RBF:
$K = \exp(-\gamma \lVert x-x' \rVert^2)$.

### 🎨 Clustering (06)
- **K-Means**: alterna asignar puntos al centroide más cercano y recalcular centroides; minimiza la inercia. Elige $k$ con el codo o la silueta.
- **DBSCAN**: agrupa por densidad, encuentra formas arbitrarias y detecta ruido.
- **Jerárquico**: fusiona clusters de forma progresiva y produce un **dendrograma**.

### 🔭 PCA (07)
Proyecta los datos sobre las direcciones de **máxima varianza**, que son los eigenvectores de la matriz de covarianza.
Sirve para visualizar, comprimir, quitar ruido y acelerar modelos. **t-SNE / UMAP** son alternativas no lineales para visualizar.

### 🧠 Redes neuronales (10)
Capas de neuronas $a = g(Wx + b)$ con activaciones no lineales (ReLU, tanh, sigmoide). Se entrenan con
**backpropagation** (la regla de la cadena para calcular gradientes) más gradient descent. Con suficientes neuronas
pueden aproximar cualquier función (*teorema de aproximación universal*), así que la regularización es clave.

### ¿Cuál uso? Guía rápida

| Situación | Buen punto de partida |
|---|---|
| Datos tabulares, quiero el mejor desempeño | Gradient Boosting (HistGradientBoosting, XGBoost, LightGBM) |
| Necesito interpretar el modelo | Regresión lineal/logística, árbol poco profundo |
| Pocos datos y muchas variables | Regresión regularizada, SVM |
| Imágenes, texto, audio | Redes neuronales (CNN, Transformers) |
| Sin etiquetas, quiero grupos | K-Means (formas redondas), DBSCAN (formas raras) |
| Muchas variables, quiero visualizar | PCA, luego t-SNE/UMAP |

## 7. Generalización: sesgo vs. varianza (08)

$$\text{Error esperado} = \text{Sesgo}^2 + \text{Varianza} + \text{Ruido irreducible}$$

| | **Underfitting** (alto sesgo) | **Overfitting** (alta varianza) |
|---|---|---|
| Síntoma | Error alto en train **y** en test | Error bajo en train, alto en test |
| Causa | Modelo demasiado simple | Modelo demasiado complejo / pocos datos |
| Remedios | Más complejidad, más variables, menos regularización | Más datos, **regularización**, modelo más simple, early stopping |

**Regularización:** agregar a la función de costo un castigo a la complejidad.
- **Ridge (L2):** $+\,\alpha\sum w_j^2$ encoge todos los coeficientes.
- **Lasso (L1):** $+\,\alpha\sum \lvert w_j \rvert$ lleva coeficientes a cero, lo que equivale a seleccionar variables.
- En redes: weight decay, dropout, early stopping, data augmentation.

## 8. Evaluación y validación (09, 11)

### Métricas de clasificación

|  | Predicho − | Predicho + |
|---|---|---|
| **Real −** | TN | FP |
| **Real +** | FN | TP |

- **Accuracy** $= \frac{TP+TN}{N}$: engaña con clases desbalanceadas.
- **Precision** $= \frac{TP}{TP+FP}$: cuando digo positivo, ¿acierto?
- **Recall** $= \frac{TP}{TP+FN}$: ¿encuentro todos los positivos?
- **F1** $= 2\frac{P\cdot R}{P+R}$.
- **ROC-AUC**: desempeño en todos los umbrales. **PR-AUC** es mejor cuando los positivos son raros.

### Métricas de regresión
**MAE**, **RMSE** (castiga más los errores grandes) y **$R^2$** (fracción de la varianza explicada).

### Validación
- **Train / validation / test**: el test se usa **una sola vez**, al final.
- **K-Fold cross-validation**: $K$ particiones, promedio ± desviación. Usa **Stratified** en clasificación y **TimeSeriesSplit** en series de tiempo.
- **Data leakage**: información del test que se cuela en el entrenamiento. Se evita metiendo todo el preprocesamiento en un `Pipeline`.

## 9. Preprocesamiento: checklist

- [ ] Valores faltantes → `SimpleImputer`
- [ ] Variables categóricas → `OneHotEncoder` / `OrdinalEncoder`
- [ ] Escalado → `StandardScaler` (KNN, SVM, redes, regresión regularizada, PCA). Los árboles **no** lo necesitan.
- [ ] Clases desbalanceadas → `class_weight="balanced"`, métricas adecuadas, ajuste de umbral
- [ ] Todo dentro de `Pipeline` / `ColumnTransformer`

## 10. Glosario rápido

**Época:** una pasada completa por los datos de entrenamiento. ·
**Batch:** subconjunto de datos usado en un paso de optimización. ·
**Feature engineering:** crear variables nuevas a partir de las existentes. ·
**Ensamble:** combinar varios modelos. ·
**Maldición de la dimensionalidad:** con muchas dimensiones los datos se vuelven escasos y las distancias pierden significado. ·
**Baseline:** modelo de referencia simple. ·
**Inferencia:** usar un modelo entrenado para predecir.

---

## 📚 Para seguir aprendiendo

- [Documentación y guía de usuario de scikit-learn](https://scikit-learn.org/stable/user_guide.html)
- *Hands-On Machine Learning with Scikit-Learn, Keras & TensorFlow*, Aurélien Géron
- *An Introduction to Statistical Learning* (gratis en [statlearning.com](https://www.statlearning.com/))
- [3Blue1Brown: serie de redes neuronales](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi)
- [Curso de Machine Learning de Andrew Ng](https://www.coursera.org/specializations/machine-learning-introduction)

¡Las contribuciones y sugerencias son bienvenidas! 🎉
