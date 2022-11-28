# Configuración del IDE
- Añadir en Arduino<Preferencias<Url extra de controlador de placa el siguiente URL para el ESP-32:
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
<img width="791" alt="Captura de pantalla 2022-11-27 a la(s) 17 53 36" src="https://user-images.githubusercontent.com/88722326/204166575-556eba46-afa1-41c7-a4ae-6db43c5d73c7.png">

- De igual manera se debe de especificar la placa y el puerto que se usará, en este caso el puerto dependerá de donde se conecte o incluso la computadora detectará el puerto en el caso de Apple, la Mac con Chip M1 en adelante detecta el puerto y solo debes de especificar en la sección de "board" la nuestra, la cual es la "FIreBeetle ESP-32".

<img width="585" alt="Captura de pantalla 2022-11-27 a la(s) 17 56 55" src="https://user-images.githubusercontent.com/88722326/204166705-368c9366-6d57-49cb-9665-3741c19084d7.png">


- Para la búsqueda de las librerías a descargar, deberás de ir en la parte izquierda del IDE en la sección de librerías y buscarlas en el espacio de búsqueda ubicado en la parte superior, ahi deberemos de buscar las librerías correspondientes.

<img width="274" alt="Captura de pantalla 2022-11-27 a la(s) 18 02 27" src="https://user-images.githubusercontent.com/88722326/204167012-10702638-65ad-4e08-ab02-037bc1fe0101.png">

- Librerias a utilizar:
- Firebase ESP 32
- ESP 32 CLIENT
- DHT11

# Implementación 

## Conectar Placa a Internet
- El primer paso para realizar el proyecto es asegurar la conexión a internet junto con la comunicación con nuestra firebase, para esto es necesario seguir los siguientes pasos e incluir las siguientes librerías.

>NOTA: el código también incluye aquellas librerías necesarias para poder habilitar algunos módulos empleados en el programa
``` c
#include <esp_wpa2.h>
#include <WiFi.h>
#include <Firebase_ESP_Client.h>
#include <addons/TokenHelper.h>
#include "Arduino.h"
#include "addons/RTDBHelper.h"
#include <String.h>
```

- Una vez habiendo habilitado los módulos wifi ahora podemos conectarnos a nuestra red definiendo unas variables en las que especificaremos la red en la cual deseamos conectarnos, nuestra identidad y nuestra contraseña. 
>NOTA: cambiar '*' por valores correspondientes 

``` C
const char* ssid = "Tec"; 
#define EAP_IDENTITY "a017*****@tec.mx"  
#define EAP_PASSWORD "***********"
```

- Finalmente utilizamos los métodos provenientes de la librería "`esp_wpa2.h`" dentro de la función "`setup()`" para ingresar a la red definida en la variable `ssid` junto con los parámetros `EAP_IDENTITY` Y `EAP_PASSWORD` debido a que la red empleada requiere de una identidad y contraseña que fueron previamente definidas en el paso anterior.

```C
// WPA2 enterprise magic starts here
WiFi.disconnect(true);
WiFi.mode(WIFI_STA);   //init wifi mode
//esp_wifi_set_mac(ESP_IF_WIFI_STA, &masterCustomMac[0]);
Serial.print("MAC >> ");
Serial.println(WiFi.macAddress());
Serial.printf("Connecting to WiFi: %s ", ssid);
//esp_wifi_sta_wpa2_ent_set_ca_cert((uint8_t *)incommon_ca, strlen(incommon_ca) + 1);
esp_wifi_sta_wpa2_ent_set_identity((uint8_t *)EAP_IDENTITY, strlen(EAP_IDENTITY));  
esp_wifi_sta_wpa2_ent_set_username((uint8_t *)EAP_IDENTITY, strlen(EAP_IDENTITY)); 
esp_wifi_sta_wpa2_ent_set_password((uint8_t *)EAP_PASSWORD, strlen(EAP_PASSWORD)); 
//esp_wifi_sta_wpa2_ent_enable(&configW);
esp_wifi_sta_wpa2_ent_enable();
// WPA2 enterprise magic ends here

WiFi.begin(ssid); 
  
while (WiFi.status() != WL_CONNECTED) {
   delay(100);
   Serial.print(".");
}

Serial.println("");
Serial.println("WiFi connected");
Serial.println("IP address: ");
Serial.println(WiFi.localIP());
```

## Conexión con Firebase
- Para lograr una conexión con nuestra base de datos debemos definir cual es nuestra _API key_ y el _URL_ de nuestra base de datos, para ello definiremos 2 variables que alojaran dichos valores

```C
// Insert Firebase project API Key
#define API_KEY "******************************"

// Insert RTDB URLefine the RTDB URL */
#define DATABASE_URL "https://**********.firebaseio.com"

//Define Firebase Data object
FirebaseData fbdo;
FirebaseAuth auth;
FirebaseConfig config;
```

- Posterior a esto, utilizando las variables previamente definidas, procedemos a realizar la configuración de la base de datos e inicializar una conexión mediante wifi utilizando la _key_ y el _URL_ dentro de la función "`setup()`". 
```C
    ///* Assign the api key (required) */
  config.api_key = API_KEY;

  /* Assign the RTDB URL (required) */
  config.database_url = DATABASE_URL;

  /* Sign up */
  if (Firebase.signUp(&config, &auth, "", "")){
    Serial.println("ok");
    signupOK = true;
  }
  else{
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  /* Assign the callback function for the long running token generation task */
  config.token_status_callback = tokenStatusCallback; //see addons/TokenHelper.h

  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);
``` 

## Envió de Datos a Firebase
- Una vez habiendo establecido una conexión con nuestra firebase ya podemos escribir valores hacia esta, pero para hacer esto es necesario definir el nombre de lo que vamos a mandar y a donde lo vamos a mandar. Como podemos observar en el código, debemos especificar la ruta del tag donde queremos escribir la información obtenida de los sensores y debemos indicar la variable de donde se va a obtener la información para escribirla en la base de datos. 
>NOTA: es necesario almacenar las lecturas de los sensores dentro de una variable para poder escribir la información a la base de datos
```C
if (Firebase.RTDB.setFloat(&fbdo, "<firebase_path>", <variable>)){
      Serial.println("PASSED");
      Serial.println("PATH: " + fbdo.dataPath());
      Serial.println("TYPE: " + fbdo.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    }
```

## Lectura de Sensores

### Temperatura / Humedad
- El primer paso es definir en el código los pines con los que el sensor se conecta al ESP32.
```C
//Temperatura-Humedad
#include "DHT.h"
#define DHTPIN 4
#define DHTTYPE DHT11
```

- Se inicializa la función del sensor.
```C
DHT dht(DHTPIN, DHTTYPE);
```

- Luego agregamos la función `dht` a la función "`setup()` para indicarle al sensor que se encienda.
```C
dht.begin();
Serial.println();
Serial.print("Connecting to ");
Serial.println(ssid);
```

- Una vez el sensor este encendido procedemos a pedirle lecturas y almacenarlas dentro de las variables, `h`, `t`, `f`, `hif` y `hic` para poder trabajar con los datos recopilados por el sensor.
```C
//Read data from the humidity temperature sensor
float h = dht.readHumidity();
// Read temperature as Celsius (the default)
float t = dht.readTemperature();
// Read temperature as Fahrenheit (isFahrenheit = true)

float f = dht.readTemperature(true);
// Compute heat index in Fahrenheit (the default)
float hif = dht.computeHeatIndex(f, h);
// Compute heat index in Celsius (isFahreheit = false)
float hic = dht.computeHeatIndex(t, h, false);
```

- Finalmente, empleando el código de [Escritura](https://github.com/ManuelZepeda16/IOT_Situacion_Problema/wiki/Lectura-y-Escritura-de-una-base-de-datos-en-Firebase-usando-Arduino-IDE#envió-de-datos-a-firebase) mandamos a la base de datos las lecturas recogidas por el sensor.
```C
// Write an Int number on the database
    if (Firebase.RTDB.setFloat(&fbdo, "test/humedad", h)){
      Serial.println("PASSED");
      Serial.println("PATH: " + fbdo.dataPath());
      Serial.println("TYPE: " + fbdo.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    }
    //count++;

    // Write an Float number on the database path test/float
    if (Firebase.RTDB.setFloat(&fbdo, "test/Temperatura C",hic )){
      Serial.println("PASSED");
      Serial.println("PATH: " + fbdo.dataPath());
      Serial.println("TYPE: " + fbdo.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    }
    //////////////
    if (Firebase.RTDB.setFloat(&fbdo, "test/TemperaturaF", hif)){
      Serial.println("PASSED");
      Serial.println("PATH: " + fbdo.dataPath());
      Serial.println("TYPE: " + fbdo.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());

    }
```

### Flama
- Primero debemos definir en el código que pines realizan la confección entre el sensor y es ESP32.
>NOTA: el sensor requiere de 2 pines de conexión por que arroja dos entradas, una digital y otra analógica 

```C
//flama     
int Fire_analog = 14;    
int Fire_digital = 12;
```

- Dentro de la función "`setup()`" inicializamos el sensor indicando que pin es con el que estaremos trabajando.
>NOTA: debido a que únicamente nos interesan las lecturas digitales solo nos enfocaremos en la variable `Fire_Digital`
```C  
pinMode(Fire_digital, INPUT);
```

- Una vez inicializado el sensor, debemos indicarle que realize lecturas y que las almacene dentro de las variables `firesensorAnalog` y `firesensorDigital` para poder hacer uso de los valores recogidos por el sensor más adelante. Ademas, indicamos salidas en terminal para checar de forma local los valore que arroja el sensor.
```C
  //flame 
  int firesensorAnalog = analogRead(Fire_analog);
  int firesensorDigital = digitalRead(Fire_digital);

  Serial.print("Fire Sensor: ");
  Serial.print(firesensorAnalog);
  Serial.print("\t");
  Serial.print("Fire Class: ");
  Serial.print(firesensorDigital);
  Serial.print("\t");
  Serial.print("\t");
```

- Finalmente, haciendo uso de las variable previamente definidas, mandamos las lecturas del sensor a la base de datos empleando el código para [escribir](https://github.com/ManuelZepeda16/IOT_Situacion_Problema/wiki/Lectura-y-Escritura-de-una-base-de-datos-en-Firebase-usando-Arduino-IDE#envió-de-datos-a-firebase).
```C
 if (Firebase.RTDB.setFloat(&fbdo, "test/Flama", firesensorDigital)){
      Serial.println("PASSED");
      Serial.println("PATH: " + fbdo.dataPath());
      Serial.println("TYPE: " + fbdo.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    };
```
### Fuerza
- Definimos en código el pin que conecta el sensor con el ESP32.
```C
#define FORCE_SENSOR_PIN 36
```

- Una vez definido el canal de comunicación entre el sensor y la placa podemos proceder a realizar una lectura, dicha lectura pasara a ser almacenada en una variable para poder ser utilizada posteriormente.

```C
float analogReading = analogRead(FORCE_SENSOR_PIN);
```

- En esta parte del código mandamos las lecturas a la terminar para checar los valores de forma local.
>NOTA: el delay otorga un tiempo entre cada ejecución para poder analizar las lecturas del sensor
```C
Serial.print("The force sensor value = ");
Serial.print(analogReading); // print the raw analog reading

if (analogReading < 10)       // from 0 to 9
  Serial.println(" -> no pressure");
else // from 800 to 1023
  Serial.println(" -> big squeeze");

delay(1000);
```

- Una vez teniendo las lecturas dentro de nuestra variable, podemos proceder a mandar las lecturas a nuestra base de datos empleando el método de [escritura](https://github.com/ManuelZepeda16/IOT_Situacion_Problema/wiki/Lectura-y-Escritura-de-una-base-de-datos-en-Firebase-usando-Arduino-IDE#envió-de-datos-a-firebase).
 
```C
 if (Firebase.RTDB.setFloat(&fbdo, "test/Presion", analogReading)){
      Serial.println("PASSED");
      Serial.println("PATH: " + fbdo.dataPath());
      Serial.println("TYPE: " + fbdo.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    };
```

### JoyStick
- Primero tenemos que establecer en el código, cuales son los pines que forman la conexión entre el sensor y el ESP32.

```C
//joystick
int JoyStick_X = 26; // Analog Pin  X
int JoyStick_Y = 27; // // Analog Pin  Y
int JoyStick_button = 25; // IO Pin

```

- Dentro de la función "`setup()`" inicializamos el sensor habilitando los pines previamente definidos.
```C
//joystick
 pinMode(JoyStick_X, INPUT);
 pinMode(JoyStick_Y, INPUT);
 pinMode(JoyStick_button, INPUT_PULLUP);
```

- Declaramos las variables que almacenaran las lecturas del sensor y mandamos su impresión a terminal para crear los resultados de manera local
>NOTA: En este proyecto la única lectura relevante el la del botón
```C
 int x, y, button;
  x = analogRead(JoyStick_X); //  X
  y = analogRead(JoyStick_Y); //  Y
  button = digitalRead(JoyStick_button); // 
  x = map(x, 0, 1023, -512, 512);
  y = map(y, 0, 1023, 512, -512);
    
  Serial.print("X : ");
  Serial.print(x, DEC);
  Serial.print(" / Y : ");
  Serial.print(y, DEC);
  Serial.print(" , B : ");
  Serial.println(button, DEC);
  delay(100);
```

- Una ves que tenemos las lectura guardadas dentro de las variables podemos mandar las lecturas a nuestra base de datos empleando el código para [escribir](https://github.com/ManuelZepeda16/IOT_Situacion_Problema/wiki/Lectura-y-Escritura-de-una-base-de-datos-en-Firebase-usando-Arduino-IDE#envió-de-datos-a-firebase) en ella.
```C
if (Firebase.RTDB.setFloat(&fbdo, "test/JoyStick_Button", button)){
      Serial.println("PASSED");
      Serial.println("PATH: " + fbdo.dataPath());
      Serial.println("TYPE: " + fbdo.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    };
```
### Display de 7 segmentos
- El objetivo de este código es poder leer un numero de la base de datos he imprimirlo en un display de 7 segmentos, teniendo en cuenta que en caso de que el numero sea mayor a 9 se imprima una "`-`". Para esto, debemos declarar cuales pines vamos a conectar dentro de un arreglo y posterior a eso debemos indicar dentro de otros arreglos que pines deben estar encendidos para poder formar un numero en el display. 

```C
int LEDs[] = {33,32,22,5,18,21,19};    // for ESP32 microcontroller

//se declaran los arreglos que forman los dígitos
int zero[] = {0, 1, 1, 1, 1, 1, 1};   // cero 
int one[] = {0, 0, 0, 0, 1, 0, 1};   // uno 
int two[] = {1, 0, 1, 1, 0, 1, 1};   // dos 
int three[] = {1, 0, 0, 1, 1, 1, 1};   // tres 
int four[] = {1, 1, 0, 0, 1, 0, 1};   // cuatro 
int five[] = {1, 1, 0, 1, 1, 1, 0};   // cinco
int six[] = {1, 1, 1, 1, 1, 1, 0};   // seis 
int seven[] = {0, 0, 0, 0, 1, 1, 1};   // siete 
int eight[] = {1, 1, 1, 1, 1, 1, 1}; // ocho 
int nine[] = {1, 1, 0, 1, 1, 1, 1};   // nueve 
int ten[] = {1, 0, 0, 0, 0, 0, 0};   // linea 
```

- Luego de indicar cuales pines ocuparemos y en que secuencia deben encenderse para formar un numero, debemos inicializar el display dentro de la función "`setup()`" para indicar que queremos recibir la salida en el display.

```C
//se inicializan los pines del display como salida
  for (int i = 0; i<7; i++) pinMode(LEDs[i], OUTPUT);
```

- Ahora, tenemos que recuperar el elemento contenido dentro del tag "_numero_" en el bucket "_test_", para realizar esto empleamos un código muy similar al utilizado al momento de [Escribir en la base de datos](https://github.com/ManuelZepeda16/IOT_Situacion_Problema/wiki/Lectura-y-Escritura-de-una-base-de-datos-en-Firebase-usando-Arduino-IDE#envió-de-datos-a-firebase) pero ahora empleamos un `getString` para leer el contenido del bucket y guardarlo dentro de nuestra variable `numero`, finalmente convertimos el string recibido a un "_int_" con la función `toInt()` y lo guardamos dentro de la variable `numero2` para poder trabajar con ella.

```C
String numero;
int numero2;
    if (Firebase.RTDB.getString(&fbdo, "test/numero")){
      numero = fbdo.stringData();
      numero2=numero.toInt();
      if (numero2<=10){
        segment_display(numero2);
      }
      else {
        segment_display(10);
      }
      }
```

- Para concluir, declaramos una función llamada "`segment_display()`" la cual recibe un valor char, que en base a su valor imprime en el display uno de sus posibles 10 estados, y una ves que el programa tenga el valor de la variable `numero2` podremos mandarla a esta función y si esta dentro del rango de casos va directo a ejecución, si no, quiere decir que estamos ante un numero mayor que nueve y de inmediato es mandado a el caso 10 el cual hace referencia a la "`-`". 

```C
//función que despliega el numero
void segment_display(unsigned char valor)
{
    switch(valor)
    {
        case 0:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], zero[i]);
                    break;
        case 1:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], one[i]);
                    break;
        case 2:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], two[i]);
                    break;
        case 3:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], three[i]);
                    break;
        case 4:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], four[i]);
                    break;
        case 5:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], five[i]);
                    break;
        case 6:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], six[i]);
                    break;
        case 7:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], seven[i]);
                    break;
        case 8:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], eight[i]);
                    break;
        case 9:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], nine[i]);
                    break;
        case 10:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], ten[i]);
                    break;

    }
}

if (numero2<=10){
        segment_display(numero2);
      }
      else {
        segment_display(10);
      }
      }
```