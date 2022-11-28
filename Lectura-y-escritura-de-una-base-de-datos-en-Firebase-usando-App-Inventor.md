# Creación de la App
>En este apartado veremos de forma detalla el proceso para poder llevar a cabo la creación de una app móvil capaz de recuperar los elementos almacenados dentro de nuestra [firebase](https://github.com/ManuelZepeda16/IOT_Situacion_Problema/wiki/Creación-de-una-base-de-datos-en-Firebase) para ser mostrados en pantalla, ademas de mandar un numero y un usuario que se almacenaran en la base de datos. Para esto, utilizaremos la herramienta [App inventor](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwiVrPGxzc77AhWIMEQIHSqsBccQFnoECAsQAQ&url=https%3A%2F%2Fappinventor.mit.edu%2F&usg=AOvVaw0OWaO6IzMS5fQkleZYWUlm), una web-app desarrollada por el MIT la cual facilita la creación de apps móviles implementando una _gui_ para el desarrollo del _front-end_ y un sistema de _bloques_ para el desarrollo del _back-end_.

## Front-end
- El primer paso sera visitar la pagina oficial de App inventor y registrarse en ella dando click en el botón **_Create Apps!_**.

<img width="1196" alt="Captura de pantalla 2022-11-27 a la(s) 9 14 42 a m" src="https://user-images.githubusercontent.com/118298542/204142765-bbc65a11-1ce5-49c1-9cdb-f5e0ff3440d0.png">

- Una vez registrados pasaremos a la creación de nuestro proyecto, en este apartado ocuparemos únicamente los elementos dentro de las categoría "_user interface_" y "_layout_" para agregar todos los campos necesarios para la lectura y escritura de datos en la firebase junto con la distribución que le queramos dar a nuestra app.

<img width="1219" alt="Captura de pantalla 2022-11-27 a la(s) 9 21 24 a m" src="https://user-images.githubusercontent.com/118298542/204143159-8febcea7-f18a-4ac8-adea-9ceb633aab10.png">

- Los elementos que utilizaremos serán el botón, label y text box junto con algún layout que vaya de acuerdo con la forma en la que creamos más conveniente para que se muestren los datos. Al momento de plasmar los elementos en nuestro proyecto, usaremos los labels para agregar todos los elementos de texto, y para recibir los inputs de los usuarios utilizaremos las text box, finalmente para controlar los ciclos de ejecución agregaremos un botón que habilite el envío de datos desde la app.
>**NOTA**: Para poder darle formato al texto de un label se pueden alterar la opciones de _properties_ una vez que se haya dado click en el label que se quiera editar
 
<img width="1220" alt="Captura de pantalla 2022-11-27 a la(s) 9 48 46 a m" src="https://user-images.githubusercontent.com/118298542/204144469-28bbacda-be65-49b3-839c-99c510305aa9.png">

## Back-end
- Para comenzar con el back-end es necesario que se implemente el modulo "_FirebaseDB_" el cual habilita la comunicación entre la app y la base de datos. Una vez implementando, en el apartado de "_properties_" podremos ingresar la _key_ y el _url_ de nuestra base de datos, ademas de indicarle el bucket con el cual vamos a estar trabajado.

<img width="1220" alt="Captura de pantalla 2022-11-27 a la(s) 10 42 49 a m" src="https://user-images.githubusercontent.com/118298542/204148600-32de2049-104e-421a-bad4-b1b701ebbc53.png">

- Finalmente se deben implementar los bloques que determinaran el funcionamiento e interacción de la aplicación con la base de datos, para esto partiremos de un bloque "_when <>.DataChanged_" el cual actualizará los valores cada vez que estos cambien dentro del firebase y en este estableceremos condiciones que serán evaluadas en base a lo que nos devuelva la query a la base de datos, y en caso de que el tag coincida con los valores establecidos en los bloque, el valor de la query pasará a reemplazar el valor del label que hace referencia a un tag dentro de nuestra aplicación. Finalmente debemos establecer el comportamiento del botón al momento de ser presionado, para esto empleamos un bloque "_when <>.click_" el cual escribe en la base de datos dentro del tag "_numero_" y "_usuario_" los valores decimales de las _text box_ que reciben el input del usuario.  

<img width="739" alt="Captura de pantalla 2022-11-27 a la(s) 11 42 30 a m" src="https://user-images.githubusercontent.com/118298542/204151158-2e8a124f-bfd4-4446-966c-984669297a5e.png">

## Implementación 
Una vez que la aplicación esta completa procederemos a descargarla dentro de nuestro dispositivo móvil, para esto el primer paso es dirigirse a la play store en nuestro dispositivo y descargar la aplicación "AppInventor", luego dar click sobre el botón "**Escanear código Qr**". Finalmente en la computadora, daremos click sobre la opción "_connect_" y luego sobre "_AI companion_" para poder generar un código Qr y vincular la app al dispositivo móvil.
>NOTA: El software no corre de forma correcta en IOS por lo que es necesario un dispositivo android   

<img width="1225" alt="Captura de pantalla 2022-11-27 a la(s) 12 13 52 p m" src="https://user-images.githubusercontent.com/118298542/204152533-c82d7e88-52f4-4fdc-99f2-b2504064baf6.png">

## Resultados
![IMG_0386](https://user-images.githubusercontent.com/118298542/204359869-e92fa09b-5999-4f10-ac89-eb8841e4ffa2.jpg)

![IMG_0385](https://user-images.githubusercontent.com/118298542/204359766-39120c7b-0bc7-4f67-9fef-cf354f2ca8ef.jpg)



