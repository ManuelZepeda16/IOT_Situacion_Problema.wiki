# Contenido
* [¿Qué es Firebase?](https://github.com/ManuelZepeda16/IOT_Situacion_Problema/wiki/Creación-de-una-base-de-datos-en-Firebase#qué-es-firebase)
* [Configuración de la base de datos](https://github.com/ManuelZepeda16/IOT_Situacion_Problema/wiki/Creación-de-una-base-de-datos-en-Firebase#configuración-de-la-base-de-datos)
* [Llaves de acceso a la base de datos](https://github.com/ManuelZepeda16/IOT_Situacion_Problema/wiki/Creación-de-una-base-de-datos-en-Firebase#laves-de-acceso-a-la-base-de-datos)

## ¿Qué es Firebase?
Es una plataforma digital que tiene la finalidad de brindar una mayor facilidad a los usuarios para el desarrollo de aplicaciones móviles o web de forma eficiente. A su vez, [Firebase](https://firebase.google.com) tiene como objetivo mejorar el rendimiento de las aplicaciones a través de sus diversos módulos. En nuestro caso, decidimos emplear esta aplicación, ya que nos brinda la oportunidad de disponer de una base de datos e tiempo real, lo cual es de gran utilidad, ya que podemos monitorear el desempeño de nuestros sensores de manera constante.


## Configuración de la base de datos
Lo primero que tenemos que hacer una vez nos encontremos en la página principal de Firebase es iniciar sesión con alguna cuenta y después seleccionar la opción ***Comenzar*** o ***Ir a la consola*** lo cual nos llevará a loa ventana donde podemos gestionar nuestros proyectos. 

<img width="1903" alt="Screenshot 2022-11-16 at 10 53 55" src="https://user-images.githubusercontent.com/118290138/202244230-8a30d313-c334-407b-ac27-9cd923bef4d2.png">

Una vez, nos encontremos dentro del apartado correspondiente a la gestión de proyectos tendremos que seleccionar la opción de ***Agregar un nuevo proyecto***, lo cual nos permitirá crear una nueva base de datos para nuestra aplicación a través de las múltiples herramientas de las que disponemos.

<img width="1700" alt="Screenshot 2022-11-16 at 11 01 25" src="https://user-images.githubusercontent.com/118290138/202245424-119175db-c148-4b7f-b4aa-c9bc8719e47c.png">

Cuando le hayamos dado un nombre válido a nuestro proyecto, podremos acceder a la interfaz principal del mismo, donde seremos capaces de manipular su funcionamiento y configuración con la finalidad de poder recibir información por medio de código en Arduino y Python. No obstante, antes de ello tendremos que crear la base de datos, puesto que lo único que hemos creado hasta el momento es el espacio para el proyecto, para ello tendremos que seleccionar la opción ***Realtime Database***. 
<img width="1684" alt="Screenshot 2022-11-16 at 11 19 24" src="https://user-images.githubusercontent.com/118290138/202249329-832ceafe-6ed8-43d6-87e3-48f953a1128f.png">

Cuando hayamos seleccionado la opción de ***Realtime Database*** tendremos que proceder a dar click en la sección llamada ***Crear una base de datos***
<img width="1690" alt="Screenshot 2022-11-16 at 11 36 28" src="https://user-images.githubusercontent.com/118290138/202254199-627ae5ee-5421-4088-ac4b-b6fc1bf5ea9a.png">

Una vez hayamos realizado esto se nos desplegara un menú que nos permitirá seleccionar una zona que corresponderá al servidor donde se almacenará la base de datos. Tendremos que seleccionar la opción de Estados Unidos ya que es la zona más cercana a nuestra localidad. Después de esto, es importante que también seleccionemos la opción de ***Modo de prueba***, ya que estaremos trabajo de forma local. 
<img width="817" alt="Screenshot 2022-11-16 at 11 44 25" src="https://user-images.githubusercontent.com/118290138/202255255-60682b88-91ca-4ae6-8409-5e17b609b949.png">

Después de haber creado nuestra base de datos, tendremos que modificar los permisos de la base de datos para que cualquier usuario pueda leer o escribir en nuestra base de datos. Para ello tendremos que acceder a la sección de **Reglas** y cambiar los números después de las palabras *read* y *write* por un ***True***.  Posterior a esto simplemente le damos en ***Publicar***. 
<img width="1367" alt="Screenshot 2022-11-16 at 11 57 12" src="https://user-images.githubusercontent.com/118290138/202257117-0e433945-c786-44ed-9364-a9fba815a0df.png">

### Authetication
Posteriormente, tenemos que dar de alta al tipo de usuarios que podrán acceder a la base de datos. En nuestro caso tendremos que seleccionar dos opciones, ***Correo electrónico*** y ***Anónimo***. Esto se debe a que cuando usamos el script de Python, tenemos que acceder a una cuenta de correo electrónico y una contraseña para poder tener el acceso de lectura y publicar dentro de la base de datos. Pero cuando enviamos información desde la placa ESP-32 no tenemos esta opción, por los que tendremos habilitar la opción de acceso de forma anónima.
 
<img width="1258" alt="Screenshot 2022-11-16 at 12 10 59" src="https://user-images.githubusercontent.com/118290138/202259835-0230242f-10c5-4c77-b065-9db4296e9ee5.png">

## Laves de acceso a la base de datos

Dentro de la página principal de nuestro proyecto, tendremos que agregar Firebase a una **App Web**, lo cual puede ser realizado desde la página principal del proyecto, esto con la finalidad de poder acceder a la configuración de la base de datos, ya que será esencial para etapas posteriores del proyecto, puesto que es en esta sección donde se encuentra nuestra ***apiKey*** y la ***URL*** de la base de datos.
<img width="1802" alt="Screenshot 2022-11-17 at 9 46 36" src="https://user-images.githubusercontent.com/118290138/202492516-bd0ec58f-8647-466f-be47-f8d24894dc35.png">

Posterior a ellos se nos desplegara un menú que mostrara la configuración de nuestra base de datos, donde no hace falta modificar nada, simplemente hay que seleccionar la opción de ***Ir a la consola***
<img width="831" alt="Screenshot 2022-11-17 at 9 47 54" src="https://user-images.githubusercontent.com/118290138/202493217-faa73335-8b54-4fda-84bc-30cfb27df91a.png">

Finalmente tenemos nuestra base de datos configurada para los fines prácticos de la presente Situación Problema. 








