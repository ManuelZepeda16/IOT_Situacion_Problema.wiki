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
En el caso de la Situación Problema. lo que buscamos con el código que se mostrará a continuación es que se imprima en nuestra terminal todas las mediciones de los sensores, así como el **numero** y **usuario** enviados desde un dispositivo móvil empleando el *App Inventor*.
Antes de proseguir con el código, hemos de decir que si se envía un número mayor a nueve desde el *App Inventor* nuestro programa mostrara en el campo de dígito una alerta de que el numero esta fuera del rango, además actualizara el ***usuario*** dentro de la base de datos por un mensaje que dice ***numero mayor a 9***. 

Similar a los códigos que se mostraron con anterioridad, lo primero que tenemos que hacer es importar la librería de ***pyrebase***, la cual nos permite interactuar con todas las herramientas de manipulación de bases de datos.
```python
import pyrebase
```
Una vez hayamos hecho lo anterior, tenemos que guardar dentro de una variable, toda la información de nuestra base de datos, incluyendo la ***apiKey*** y la ***URL*** de la misma, que pueden ser encontrados en la sección de configuración de la base de datos. 
```python
config = { #Configuracion de la firebase
"apiKey" : "AIzaSyAWJVYq8o_8DJFNpbl5CMhW28S2Ayyd8DM", 
"authDomain" : "proyecto1-a433f.firebaseapp.com",
"databaseURL": "https://proyecto1-a433f-default-rtdb.firebaseio.com",
"projectId" :"proyecto1-a433f",
"storageBucket" : "proyecto1-a433f.appspot.com",
"messagingSenderId" : "536267312725",
"appId" : "1:536267312725:web:4ba32ddfb6e76a14658edc",
"measurementId" :  "G-B4YEYPY2BW"
}
```
Después, por medio e las herramientas que nos proporciona la librería de ***pyrebase*** tenemos que, primero inicializar los identificadores, después acceder a la base de datos con la configuración que guardamos en su respectiva variable y finalmente señalar el bucket del que se estará obteniendo la información. 

```python
firebase = pyrebase.initialize_app(config) #inicializamos con los identificadores 
db = firebase.database() #acceso a la base de datos
info = db.child("test").get() #entreamos al bucket donde estan guardados los elementos
```
De esta manera se el *ciclo for* que emplearemos para recorrer cada uno de los elementos disponibles dentro de la base de datos, lo cual puede ser delimitado mediante la función ```each()```.

```python
for item in info.each():
```

1. Para poder extraer el nombre de la etiqueta de un elemento dentro de nuestra base de datos tenemos que emplear la función ```key()```.
2. En orden de extraer el contenido de una etiqueta en cuestión se emplea la función ```val()```.

Una vez, tenemos claro el funcionamiento de las herramientas previamente mencionadas, lo primero que haremos será imprimir el usuario en nuestra terminal mediante el siguiente condicional:

``` python
 if(item.key()=="usuario"):
        print(f'{item.key()} = {item.val()}')
```
Para el caso del número, tenemos que agregar más condicionales para detectar primero si el valor del número es mayor a 9 o no. En caso de que sea menor, simplemente imprimimos de manera normal el contenido de la etiqueta, pero en caso de ser mayor, lo que hacemos es actualizar el usuario por medio de la función ```update()``` como podemos ver a continuación: 

``` python
elif(item.key()=="numero"): 
        if(int(item.val())>9):
            db.child("test").update({"usuario":"elemento mayor a 9"}) #cambio de usuario dentro de la base de datos
            print("Numero mayor que 9")
        else:
            print(f'Numero = {item.val()}')    
```
Una vez hecho lo anterior, seguimos iterando dentro de nuestro *bucket* e imprimiendo los calores de Temperatura y humedad con las funciones previamente mencionadas. 
``` python 
elif("Temperatura C" == item.key()): 
        print(f'{item.key()} = {item.val()}°C')
    elif("TemperaturaF" == item.key()):
        print(f'{item.key()} = {item.val()}°F')
    elif("humedad" == item.key()): 
        print(f'{item.key()} = {item.val()}')
```

Por otro lado, taráramos los valores de **Flama** y **JoyStick_Button** como valores *booleanos*, ya que su lectura solo varía entre 1 y 0. 
``` python
elif("Flama" == item.key()): 
        if(item.val()==False):
            print("No hay presencia de flama")
        else:
            print("Hay presencia de flama")

    elif("JoyStick_Button" == item.key()): 
        if(item.val()==False):
            print("Estas presionando el boton")
        else:
            print("No estas presionando el boton")
```
Finalmente, imprimimos nuestra última lectura que corresponde a presión.
``` python
elif("Presion" == item.key()):  
        print(f'{item.key()} = {item.val()}')
```

### Output en caso de que el número sea menor a 9

**Base de datos:**

<img width="512" alt="Screenshot 2022-11-27 at 9 49 50" src="https://user-images.githubusercontent.com/118290138/204144362-b474c095-d861-44ed-95b9-a4f0a82a5e18.png">

**Terminal:**

<img width="1168" alt="Screenshot 2022-11-27 at 9 48 16" src="https://user-images.githubusercontent.com/118290138/204144318-4be772cf-53e1-4484-8219-4c660dcb4681.png">

### Output en caso de que número sea mayor que 9

**Base de datos (antes de la actualización):**


<img width="651" alt="Screenshot 2022-11-27 at 9 50 58" src="https://user-images.githubusercontent.com/118290138/204144433-3b3c232c-c342-4394-b77d-2a72f4721566.png">

**Terminal:**


<img width="1163" alt="Screenshot 2022-11-27 at 9 53 20" src="https://user-images.githubusercontent.com/118290138/204144518-f1dc9256-f3fd-4160-bf67-78d49466a780.png">

**Base de datos (después de la actualización):**


<img width="549" alt="Screenshot 2022-11-27 at 9 54 39" src="https://user-images.githubusercontent.com/118290138/204144563-e950ec08-081f-4c83-b5ea-3feef6bede27.png">







