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