# Roles de cada integrante

* Líder de proyecto: Juan Anzola (97 puntos)

* Ingeniero de datos: Camilo Morrillo (90 puntos) 

* Ingeniero de software responsable del diseño de la aplicación y resultados: Juan Anzola , Mateo Anaya y Camilo Morillo

*  Ingeniero de software responsable de desarrollar la aplicación final: Mateo Anaya (90 puntos)

# Objetivos

* Automatizar un proceso replicable para aplicar la metodología de analítica de textos en
la construcción de modelos analíticos.

* Desarrollar una aplicación que utilice un modelo analítico basado en aprendizaje
automático y sea de interés para una organización, empresa o institución y en particular
para un rol existente en alguna de ellas.

# Proceso de automatización del proceso de preparación de datos, construcción del modelo, persistencia del modelo y acceso por medio de API

Para la automatizacion de la preparacion de datos se creo un pipeline para realizar el preprocesamiento de texto. En dicho preprocesamiento se realiza una limpieza del texto al remplazar caracteres especiales por sus contrapartes, tal como se muestra a continuacion: Ã¡': 'á', 'Ã©': 'é', 'Ã­': 'í', 'Ã³': 'ó', 'Ãº': 'ú', 'Ã±': 'ñ', 'Ã': 'í', 'Â': '', 'Ã¼': 'ü'. Posteriormente se procede a remover los caracteres no ASCII y a pasar el texto a minusculas. Luego se remueve la puntuacion y las stopwords de forma que se tenga un texto con solo las palabras claves para el correspondiente entrenamiento. Finalmente se procede a realizar la lematizacion de las palabras del texto y se realiza el entrenamiento del modelo.

Luego de realizar el preprocesamiento de los textos se procede a hacer la vectorizacion de estos con un TFIDF Vectorizer con tal de convertir el texto en una matriz de caracteristicas TF-IDF. Con dicha informacion se realiza el entrenamiento del modelo (Ya sea Multinomial NB, SVC o RFC) ajustando dichos modelos a los textos preprocesados y vectorizados. Con tal de realizar una persistencia de los modelos se exporta el joblib de los tres modelos implementados con tal de utilizar dichos modelos entrenados en la API implementada.

Para la implementacion de la API se utilizo el framework _Flask_ . Aqui se implementaron dos endpoints _/predict_ y _/retrain_ los cuales se encargaran de realizar predicciones de textos y de reentrenar el modelo. 

* **predict:** Para el endpoint de predict se requiere un JSON con dos campos, text y model, dichos campos corresponden al texto sobre el cual se realizara la prediccion y al modelo con el cual se realiza. Este endpoint retorna un JSON con tres campos que describen la prediccion realiza, las probabilidades obtenidas y la correspondiente precision.

* **retrain:** El endpoint encargado de realizar el reentramiento de los modelos, este requiere un JSON con los campos text, label y model. Dichos campos indican el texto con el cual se reentrenara el modelo (Caracteristicas), la etiqueta correspondiente al texto y el modelo que se reentrenara. Este endpoint retorna un JSON con los campos de accuracy, precision, recall, F1_score.

# Desarrollo de la aplicacion y justificacion

El usuario principal de esta aplicación sería alguien dentro de una organización que busca alinear sus actividades o proyectos con los Objetivos de Desarrollo Sostenible (ODS). Este usuario podría ser:

* Analista de sostenibilidad: Encargado de evaluar y medir el impacto de las iniciativas de la organización en términos de los ODS.

* Consultor de impacto social: Trabaja asesorando a empresas u organizaciones para cumplir con los estándares de sostenibilidad global.

* Gerente de responsabilidad social corporativa (RSC): Responsable de garantizar que las acciones de la organización estén alineadas con los ODS y otros marcos de sostenibilidad.

Esta aplicación podría integrarse en un proceso de reporte o evaluación del impacto de los proyectos dentro de la organización. Un flujo de trabajo típico podría ser:

* El usuario ingresa un texto que describe una actividad, proyecto o iniciativa.
* La aplicación clasifica el texto bajo el ODS correspondiente (por ejemplo, ODS 3: Salud y bienestar).
* Con base en la predicción, se generan reportes de alineación con los ODS o se ajustan estrategias para asegurar el cumplimiento con las metas de sostenibilidad.

La capacidad de reentrenar los modelos es clave para garantizar que la herramienta se mantenga precisa con el tiempo, ya que los proyectos y enfoques pueden evolucionar. Por lo tanto, los datos más recientes y específicos de la organización pueden afinar el modelo de predicción para reflejar cambios en las prioridades o enfoques de sostenibilidad.

Para estos roles, la aplicación es crucial porque:

* Automatización: Facilita la clasificación rápida y precisa de grandes volúmenes de información, ahorrando tiempo y esfuerzo manual.

* Toma de decisiones: Mejora la capacidad de evaluar el impacto de proyectos en función de su alineación con los ODS, lo que ayuda en la planificación estratégica.

* Cumplimiento y reputación: Permite garantizar que la organización esté alineada con marcos internacionales de sostenibilidad, lo cual es importante tanto para el cumplimiento normativo como para la reputación.