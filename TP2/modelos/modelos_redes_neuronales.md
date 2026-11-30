# Modelos de redes neuronales

Los modelos de la red neuronal no están en el repositorio porque son muy pesados: cada transformer (BETO / BERTIN) ocupa unos 450 MB y GitHub no acepta archivos de más de 100 MB.

Están todos en esta carpeta de Google Drive:

**[Modelos de redes neuronales - Grupo 03](https://drive.google.com/drive/folders/1K-wTh5cD39IVdK-9PhrcZ2c_tEZFfhNc?usp=sharing)**

## Contenido

| Carpeta | Modelo |
|---|---|
| `final/` | **Modelo final** (el de la submission a Kaggle): BETO con pesos por clase, texto crudo, lr 3e-5, 2 epochs, reentrenado con el 100% del train. Kaggle: 0.73326 |
| `it0_mlp/` | Iteración 0: perceptrón multicapa (Keras) sobre TF-IDF |
| `it1_beto_base/` | Iteración 1: BETO sin pesos por clase, lr 2e-5 |
| `it2_beto_pesos/` | Iteración 2: BETO con pesos por clase, lr 2e-5 |
| `it3_beto_lr3e-05/` | Iteración 3: BETO con pesos por clase, lr 3e-5 |
| `it3_beto_lr5e-05/` | Iteración 3: BETO con pesos por clase, lr 5e-5 |
| `it4_bertin/` | Iteración 4: BERTIN con pesos por clase, lr 2e-5 |
| `it5_limpio/` | Iteración 5: BETO con pesos por clase y texto limpio, lr 3e-5 |

Cada carpeta tiene el modelo entrenado (`.joblib`), su configuración, sus métricas en validación local, las probabilidades de validación y test y la submission (`final/` no tiene probabilidades de validación, porque se entrenó con el 100% del train). En la raíz están también `comparacion_iteraciones.csv` (tabla comparativa) y `it0_mlp_busqueda.csv` (búsqueda de hiperparámetros de la MLP).
