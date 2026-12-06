# M11 P03 — OCR y TF-IDF para comentarios multimedia

Trabajo individual: Franz Gerardo Moscoso Arroyo, Universidad Amazónica de Pando.

## Ejecución y evidencia
El notebook P03_multimedia_TFIDF.ipynb contiene 11 celdas de código ejecutadas y sus salidas. La versión HTML permite consultar el código y los resultados sin instalar Python. Se adaptaron las celdas 5, 6, 8, 9 y 10 de la práctica 2. Se conserva la separación temporal y por familias; TF-IDF se ajusta solo con entrenamiento y C se selecciona con validación. Las imágenes se generan desde 15 comentarios de prueba, uno por combinación de clases, con dos calidades. OCR recibe solo los píxeles; las etiquetas se usan únicamente para evaluar.

## Reproducción
Python 3.13.5, Tesseract 5.5.0 con idioma spa; se ejecutó en Linux. Instalar el motor Tesseract y los datos de idioma español (en Debian/Ubuntu: `sudo apt install tesseract-ocr tesseract-ocr-spa fonts-dejavu-core`). En Windows instalar Tesseract OCR con spa.traineddata; el notebook admite la ruta estándar del ejecutable y la fuente Arial. No requiere MySQL ni credenciales. Desde la raíz del proyecto:

```sh
python -m pip install -r requirements.txt
python -m jupyterlab
```

Abrir el notebook, elegir el kernel correspondiente, y ejecutar todas las celdas. Las fuentes y las versiones del motor pueden producir pequeñas diferencias. Para una nueva imagen de texto español, ejecutar `predecir_imagen(Path('mi_comentario.png'))` después del entrenamiento. Los modelos serializados deben cargarse únicamente desde archivos confiables y con versiones compatibles.

## Archivos
- `datos/`: corpus sintético original proporcionado por el docente.
- `imagenes/`: 30 imágenes de entrada generadas para el experimento.
- `resultados/`: métricas, predicciones por imagen, gráficos y modelos.
- `P03_multimedia_TFIDF.ipynb` / `.html`: notebook ejecutado y versión de consulta.

Las métricas de 15 textos por condición no equivalen a una evaluación de campo ni a 30 observaciones independientes. No se procesan señas, objetos, voz ni fotografías reales.

## Alcance del repositorio público
Se publica el notebook ejecutado y las métricas agregadas. El corpus proporcionado por el docente no se redistribuye aquí. Para reproducir el entrenamiento, obtener el archivo autorizado `comentarios_cursos.txt` y colocarlo en `datos/`. El notebook genera las imágenes del experimento y los resultados al ejecutarse.
