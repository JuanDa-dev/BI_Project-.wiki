# Entendimiento del negocio.
El Fondo de Poblaciones de las Naciones Unidas (UNFPA1) junto con entidades públicas y 
haciendo uso de diferentes herramientas de participación ciudadana, busca identificar 
problemas y evaluar soluciones actuales, relacionando la información dada por los 
ciudadanos con los diferentes Objetivos de Desarrollo Sostenible (ODS). Los ODS fueron 
adoptados por las Naciones Unidas en 2015 como un llamamiento universal para poner fin 
a la pobreza, proteger el planeta y garantizar que para el 2030 todas las personas disfruten 
de paz y prosperidad2. 
En este contexto, uno de los procesos que requiere mayor esfuerzo es el análisis de la 
información textual recopilada, ya que consume muchos recursos, que incluyen la 
participación de un experto.  Es así como el UNFPA quiere desarrollar un proyecto con 
ustedes, donde el objetivo principal es relacionar de forma automática opiniones de los 
ciudadanos con los ODS 3, 4 y 5. A nivel de la solución a plantear deben aplicar la 
metodología de desarrollo de aplicaciones analíticas para crear un modelo analítico que sea 
utilizado y reentrenado por medio de una aplicación web o móvil a partir de un conjunto de 
opiniones que contienen texto en lenguaje natural.

# Objetivos.
  * Objetivo Principal: Desarrollar 3 modelos analíticos para clasificar opiniones de los ciudadanos en función de su relación con los ODS.
## Objetivos Secundarios:
  * Mejorar la eficiencia en el análisis de datos textuales.
  * Facilitar la toma de decisiones basada en datos alineados con los ODS.

# Descripción de lo que verás en el proyecto. 
En esta etapa será científico de datos. El científico de datos tiene la responsabilidad de 
seguir un proceso replicable y de calidad, para entender los datos, prepararlos, construir el 
modelo analítico y evaluarlo, tanto a nivel cuantitativo como cualitativo. En este caso, cada 
grupo debe trabajar con opiniones que representan la voz de los habitantes locales para 
identificar las problemáticas de su entorno en términos de los ODS 3,4 y 5. En esa tarea se 
requiere construir un modelo analítico que permita relacionar de forma automática nuevas 
opiniones, al igual que analizar las palabras que llevan a relacionar una opinión con un ODS. 

# Arquitectura del Proyecto 
  * Se usó ASUM-DM para ir desarrollando el proyecto parte por parte y un pseudo scrum para ir
dejando tareas, insights e hitos a cumplir. 

## Asignamos roles a los (3) miembros del equipo 
  *Juan: Líder del Proyecto & Datos
  *Mateo: Lider de negocio
  *Camilo: Lider de analítica 

Cada uno con una dedicación promedio de 3-4 horas divididas en semana y media. 

# Librerías e Imports 
  * NUMPY
  * PANDAS
  * NLTK
  * SCIKIT-LEARN
# Entendimiento del negocio y enfoque analitico

![image](https://github.com/user-attachments/assets/246506b7-26b7-4192-91de-e49d227aeded)


# Entendimiento de los datos 
El conjunto de datos proporcionado consiste en fragmentos textuales que abordan temas relacionados con la igualdad de género, políticas públicas, y análisis socioeconómico desde diferentes perspectivas, incluyendo reformas legales, participación política, y desigualdades en el mercado laboral. Cada fragmento está etiquetado con un valor de 5, lo que sugiere una categorización que puede estar relacionada con la relevancia o tema específico dentro de un estudio más amplio sobre los Objetivos de Desarrollo Sostenible (ODS). Para entender estos datos, es importante analizar la distribución de temas, identificar palabras clave, y determinar cómo estas ideas se alinean con los ODS, especialmente los ODS 3, 4, y 5, que se centran en salud, educación y equidad de género.

# Preparación y limpieza de datos

El código realiza un exhaustivo proceso de limpieza y preprocesamiento de texto en los conjuntos de datos de entrenamiento y prueba. Primero, se corrigen caracteres especiales y codificaciones incorrectas, eliminando caracteres no deseados y espacios en blanco adicionales. Luego, se convierte el texto a minúsculas, se eliminan las puntuaciones y las palabras que no son ASCII, y se eliminan las palabras vacías (stopwords) utilizando una lista de stopwords en español. Finalmente, se aplica lematización usando la biblioteca spaCy, que reduce las palabras a sus formas base o raíces, mejorando la consistencia de los datos para su posterior análisis. Este proceso prepara los textos para ser utilizados en modelos de aprendizaje automático, asegurando que la información sea precisa y relevante.


# Modelos de aprendizaje usados 
## MultnomialNB
Es un clasificador basado en el modelo de Naive Bayes, ideal para problemas de clasificación con características categóricas, como texto. Utiliza la distribución multinomial para modelar la probabilidad de cada clase dado un conjunto de características.
### Métricas de evaluación
  * Accuracy
    ![Image5](https://github.com/user-attachments/assets/61333d3e-d147-4bf6-a0df-c99a238347d6)
  * Cross Validation
    ![Image6](https://github.com/user-attachments/assets/ec0d9fba-2eef-4c1c-a4f4-8e91100d4488) 

## Support Vector Machine
Es un clasificador que busca encontrar el hiperplano óptimo que separa las clases en el espacio de características. SVM es eficaz en espacios de alta dimensión y para problemas de clasificación complejos.
### Métricas de evaluación
  * Accuracy
     ![Imagen3](https://github.com/user-attachments/assets/48c82967-aad4-48d1-aaf4-84ac5a2105a6)
  * Cross Validation
     ![Imagen4](https://github.com/user-attachments/assets/0cf90763-c3ef-4d86-bffc-ed327cec7c44)
## Random Forest
Es un ensamblaje de árboles de decisión que mejora la precisión mediante la agregación de múltiples árboles entrenados en subconjuntos aleatorios de datos. Reduce el riesgo de sobreajuste y es robusto a variaciones en los datos.
### Métricas de evaluación
  * Accuracy
    ![Imagen1](https://github.com/user-attachments/assets/434f84ce-3fea-4a5d-b8a6-d48884d2fdab)
  * Cross Validation
    ![Imagen2](https://github.com/user-attachments/assets/4a47b109-d9fe-450c-b6f0-a82af04464a1)

# Mapa de actores relacionado con el producto de datos creado

![Imagen de WhatsApp 2024-09-07 a las 13 35 59_08a02770](https://github.com/user-attachments/assets/c5173bd8-c544-41c4-9901-7d57aa74cd5b)






