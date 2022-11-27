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
```

## Envió de Datos a Firebase
