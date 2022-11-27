# Configuración del IDE

# Implementación 

## Conectar Placa a Internet
- El primer paso para realizar el proyecto es asegurar la conexión a internet junto con la comunicación con nuestra firebase, para esto es necesario incluir las siguientes librerías.
>NOTA: el código también incluye aquellas librerías necesarias para poder habilitar algunos módulos empleados en el programa
``` c
#include <esp_wpa2.h>
#include <WiFi.h>
#include <Firebase_ESP_Client.h>
#include <addons/TokenHelper.h>
#include "Arduino.h"
#include "addons/RTDBHelper.h"
#include <String.h>
#include "DHT.h"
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
void setup() {
    Serial.begin(115200);
    delay(10);
    Serial.println(F("DHTxx test!"));

    dht.begin();

    Serial.println();
    Serial.print("Connecting to ");
    Serial.println(ssid);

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

- Posterior a esto, utilizando las variables previamente definidas, procedemos a realizar la configuración de la base de datos e inicializar una conexión mediante wifi utilizando la _key_ y el _URL_. 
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

```C
```

### Flama

```C
```

### Fuerza

```C
```

### JoyStick

```C
```

### Display de 7 segmentos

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


```C
//se inicializan los pines del display como salida
  for (int i = 0; i<7; i++) pinMode(LEDs[i], OUTPUT);
```


```C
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
```