# Contenidos 
* [Información que debemos extraer de la base de datos](https://github.com/ManuelZepeda16/IOT_Situacion_Problema/wiki/Lectura-y-Escritura-de-una-base-de-datos-en-Firebase-usando-Python#información-que-debemos-extraer-de-la-base-de-datos)
* [Escritura dentro de la base de datos](https://github.com/ManuelZepeda16/IOT_Situacion_Problema/wiki/Lectura-y-Escritura-de-una-base-de-datos-en-Firebase-usando-Python#escritura-dentro-de-la-base-de-datos)
* [Lectura dentro de la base de datos](https://github.com/ManuelZepeda16/IOT_Situacion_Problema/wiki/Lectura-y-Escritura-de-una-base-de-datos-en-Firebase-usando-Python#lectura-dentro-de-la-base-de-datos)
* [Lectura y escritura del Proyecto](https://github.com/ManuelZepeda16/IOT_Situacion_Problema/wiki/Lectura-y-Escritura-de-una-base-de-datos-en-Firebase-usando-Python#lectura-y-escritura-del-proyecto)

## Información que debemos extraer de la base de datos
Antes de extraer información de la base de datos, tenemos que obtener la **apiKey** de la misma, así como su **URL** correspondiente, ya que tendremos que incluirlos en nuestro script de python. Para ello tendremos que acceder a la sección de **Configuración de proyecto** y descender hasta que veamos el código siguiente:

<img width="1807" alt="Screenshot 2022-11-17 at 9 55 38" src="https://user-images.githubusercontent.com/118290138/202494734-053e776f-e334-44c9-b5cf-a4bca7051d59.png">

Una vez tengamos nuestra **apiKey** y la **URL** de la base de datos, podremos modificar nuestro script en python, ya que ahora si, podremos vincularlos.

## Escritura dentro de la base de datos

Primero importamos la librería que nos permitirá acceder a la base de datos y manipular la misma por medio del sus diversas herramientas. 
```python 
import pyrebase
```
Aquí podemos encontrar la configuración de la base de datos, es en esta sección donde debemos agregar la **apiKey** y la **URL** de nuestra base de datos. El resto de líneas no las manipulamos. 
```python 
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
```

Por otra parte es en esta sección de código donde accedemos a nuestra base de datos y creamos dentro de la misma un **bucket** llamado *users* donde estaremos agregando el contenido de las variables **data** y **data1** que corresponden al nombre y profesión de una persona. 
```python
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

Una vez ejecutemos el programa podremos nos aparecerá un mensaje de confirmación en nuestra terminal indicándonos que la información se subió exitosamente a la base de datos. Finalmente, podremos verla reflejada en la sección de ***Realtime Database***:
<img width="1808" alt="Screenshot 2022-11-17 at 10 18 13" src="https://user-images.githubusercontent.com/118290138/202499962-1b95c66b-837c-46f5-b249-17081132faa3.png">

## Lectura dentro de la base de datos
Primero tenemos que importar la librería **pyrebase** para poder acceder a las herramientas que nos permitirán acceder y manipular el contenido de la base de datos. 
``` python
import pyrebase
```
Aquí es donde podemos apreciar la configuración de nuestra base de datos, similar al método de escritura, simplemente agregamos la **apiKey** y la **URL** de la base de datos, con la finalidad de vincularla con nuestro *script*. 
``` python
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
```
Por otra parte, empleamos en este bloque de código los métodos de la librería que nos permiten acceder a la base de datos y apreciar su contenido, siendo estos ***initialize_app()*** y ***.get()***. Posteriormente, haciendo uso de un ciclo for, recorrimos el contenido de la base de datos (concretamente del ***bucket*** *users*) e imprimimos el contenido. 
``` python
firebase = pyrebase.initialize_app(config)
#accesing database in firebase
db = firebase.database()
#reading some atributes of the onKey elements
all_users = db.child("users").get()
for users in all_users.each():
    print(users.val())
    print(users.key())
```

Después de ejecutar el código, pudimos ver el contenido de nuestra base de datos en terminal como se muestra a continuación:
<img width="1154" alt="Screenshot 2022-11-17 at 10 37 37" src="https://user-images.githubusercontent.com/118290138/202504431-f51732d0-21f1-4f63-bf91-f50c005e356a.png">

## Lectura y escritura del Proyecto




