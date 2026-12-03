
# Práctica 2 — Autoencoders

**Aprendizaje Automático II**  
Grado en Ciencia e Ingeniería de Datos  
Universidad de Las Palmas de Gran Canaria (ULPGC)

## Descripción

Este proyecto explora el uso de autoencoders convolucionales para la reconstrucción y restauración de imágenes mediante técnicas de aprendizaje profundo.

Se abordan dos problemas utilizando el conjunto de datos MNIST:

- **Denoising:** eliminación de ruido gaussiano en imágenes.
- **Super Resolution:** reconstrucción de imágenes a partir de versiones de menor resolución.

## Dataset

Se utiliza MNIST, un conjunto de datos de dígitos manuscritos compuesto por:

- 60.000 imágenes de entrenamiento.
- 10.000 imágenes de prueba.
- Resolución original de 28 × 28 píxeles.
- Imágenes en escala de grises.

## 1. Denoising Autoencoder

El objetivo es reconstruir imágenes limpias a partir de imágenes degradadas mediante ruido gaussiano.

El modelo está compuesto por un encoder convolucional y un decoder basado en convoluciones transpuestas.

### Arquitectura

| Capa | Dimensiones de salida |
|---|---|
| Entrada | 1 × 28 × 28 |
| Conv2d | 16 × 14 × 14 |
| Conv2d | 32 × 7 × 7 |
| Conv2d | 64 × 1 × 1 |
| ConvTranspose2d | 32 × 7 × 7 |
| ConvTranspose2d | 16 × 14 × 14 |
| ConvTranspose2d | 1 × 28 × 28 |

### Configuración del entrenamiento

| Parámetro | Valor |
|---|---|
| Épocas | 20 |
| Batch size | 64 |
| Learning rate | 0.001 |
| Weight decay | 0.00001 |
| Factor de ruido | 0.3 |
| Optimizador | Adam |
| Función de pérdida | MSE |
| Activaciones | ReLU y Sigmoid |

### Resultados

| Métrica | Resultado |
|---|---:|
| MSE de las imágenes ruidosas | 0.046614 |
| MSE de las imágenes reconstruidas | 0.005993 |
| Reducción del MSE | **87.14 %** |

Los resultados muestran que el modelo es capaz de reducir considerablemente el error de reconstrucción, conservando las características principales de los dígitos originales.

## 2. Super Resolution

El objetivo es reconstruir imágenes de mayor resolución a partir de imágenes de baja resolución.

Mediante autoencoders convolucionales y convoluciones transpuestas, se estudia la capacidad del modelo para recuperar la estructura y los detalles espaciales de las imágenes originales.

## Tecnologías utilizadas

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Matplotlib
- Google Colab

## Ejecución

1. Clonar o descargar el repositorio.
2. Abrir los notebooks correspondientes en Google Colab.
3. Activar el entorno de ejecución con GPU, preferiblemente.
4. Ejecutar las celdas en orden.

## Conclusiones

Los autoencoders convolucionales permiten abordar diferentes problemas de restauración de imágenes mediante el aprendizaje de representaciones internas.

Los experimentos realizados permiten estudiar la capacidad de estas arquitecturas para eliminar ruido y reconstruir imágenes degradadas, aprovechando las convoluciones para extraer características y las convoluciones transpuestas para recuperar las dimensiones espaciales.
