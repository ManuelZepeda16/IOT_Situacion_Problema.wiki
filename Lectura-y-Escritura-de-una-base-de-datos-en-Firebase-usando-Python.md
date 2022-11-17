# Contenidos 
* [Información que debemos extraer de la base de datos](https://github.com/ManuelZepeda16/IOT_Situacion_Problema/wiki/Lectura-y-Escritura-de-una-base-de-datos-en-Firebase-usando-Python#información-que-debemos-extraer-de-la-base-de-datos)
* [Escritura dentro de la base de datos](https://github.com/ManuelZepeda16/IOT_Situacion_Problema/wiki/Lectura-y-Escritura-de-una-base-de-datos-en-Firebase-usando-Python#escritura-dentro-de-la-base-de-datos)

## Información que debemos extraer de la base de datos
Antes de extraer información de la base de datos, tenemos que obtener la **apiKey** de la misma, así como su **URL** correspondiente, ya que tendremos que incluirlos en nuestro script de python. Para ello tendremos que acceder a la sección de **Configuración de proyecto** y descender hasta que veamos el código siguiente:

<img width="1807" alt="Screenshot 2022-11-17 at 9 55 38" src="https://user-images.githubusercontent.com/118290138/202494734-053e776f-e334-44c9-b5cf-a4bca7051d59.png">

Una vez tengamos nuestra **apiKey** y la **URL** de la base de datos, podremos modificar nuestro script en python, ya que ahora si, podremos vincularlos.

## Escritura dentro de la base de datos

```python 

import pyrebase

config = {
"apiKey": "AIzaSyAWJVYq8o_8DJFNpbl5CMhW28S2Ayyd8DM",
"authDomain": "esp32-aleatorios.firebaseapp.com",
"databaseURL": "https://proyecto1-a433f-default-rtdb.firebaseio.com",
"projectId": "esp32-aleatorios",
"storageBucket": "esp32-aleatorios.appspot.com",
"messagingSenderId": "197506906640",
"appId": "1:197506906640:web:160bd9370c5300a125e895",
"measurementId": "G-GH5PT1E3Z1"
}
#create authetication
firebase = pyrebase.initialize_app(config)
#accesing database in firebase
db = firebase.database()
data = {"name":"Ignacio Altamirano"}
data1 = {"job":"Periodista"}
db.child("users").push(data)
db.child("users").push(data1)
print("Data added to real time database ")
```
