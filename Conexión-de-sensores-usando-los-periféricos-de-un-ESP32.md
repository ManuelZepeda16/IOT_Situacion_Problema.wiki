# Sensores Utilizados 
> Para este proyecto se implementaron un total de 4 sensores y un display a un ESP32 para poder realizar una recopilación de variables, así como también poder enviar y recibir datos a travez de internet por medio de los módulos wifi implementados en la placa. Para poder realizar esto, se empleo el manejo de conexiones por medio de un protoboard, junto con varios cables de corriente y resistencias. 

## ESP32

![203906281-49532412-20fa-45e9-a85f-5545cdd4e197](https://user-images.githubusercontent.com/118298542/204162156-7c532e62-972d-4d07-8620-2a8f6c1eb542.png)

> El ESP32 es un soc (system on a chip) de bajo costo y bajo consumo de energía cuya módulos principales están orientados a la implementación de Wi-Fi y Bluetooth dual. Es procesador que va hasta 240 mgHz. Se logra un bajo consumo debido a los componentes de bajo consumo energético. 

## Temperatura / Humedad 

![sensor-de-temperatura-y-humedad](https://user-images.githubusercontent.com/118298542/204153452-a6fd73cc-edce-4c70-af8d-a134e1eb7776.jpg)

> El sensor de humedad cuenta con dos microsensores calibrados en función de la humedad relativa del área o de la zona, al entrar en contacto con el aire, el sensor emite una señal a los sistemas de extracción higorregulares situados en la placa del sensor. Muestra los datos mediante una señal digital en el pin de datos y no posee una salida analógica. 

## Flama

![D_NQ_NP_2X_868203-MLM44344125631_122020-F](https://user-images.githubusercontent.com/118298542/204153461-8c118322-948c-45e1-95af-54037462d259.jpg)

> Este sensor nos permite detectar la presencia de fuego, gracias al *fototransistor* que tiene integrado, el cual es sensible a la luz infrarroja y e presencia de fuego se polariza y permite el paso de corriente. La corriente pasa por una resistencia y genera una caída de voltaje. Dicho voltaje es entregado a la salida analógica y digital. 


## Fuerza

![D_NQ_NP_940831-MLM43547847881_092020-O](https://user-images.githubusercontent.com/118298542/204153468-a91ad64c-dc5b-4812-bfe5-2157b8c1baf4.jpg)

> El sensor de fuerza mide la fuerza de tensión y compresión que actúa sobre el sensor. También se denomina transductor de fuerza o célula de carga. Solo cuenta con dos pines, uno de los cuales recibe corriente y el otro siendo salida digital, que para su funcionamiento debe ser declarado mediante código (uso del pin) 


## JoyStick

![D_NQ_NP_2X_835750-MLM45685787474_042021-F](https://user-images.githubusercontent.com/118298542/204153517-fc1a7408-5f4a-4b5f-9caa-6d94d03f89b6.jpg)

> Un Joystick es un componente que nos permite transmitir dos variables analógicas relacionadas con la posición. consiste en dos potenciómetros, uno que regula el eje *x* y otro que regula el eje *y*.


## Display de 7 segmentos

![D_NQ_NP_2X_675755-MLM51903703744_102022-F](https://user-images.githubusercontent.com/118298542/204153497-e2a77f49-6a04-4a7a-a8a1-bd45119e87bb.jpg)

> Un display de 7 segmentos es un dispositivo electrónico utilizado como una forma fácil de representar números decimales. Cada *pin* del sensor representa una sección en el display y mediante código se pueden definir las combinaciones para representar números decimales. 

# Conexiones

> Vista de las conexiones sin recibir corriente. 

![IMG_0376](https://user-images.githubusercontent.com/118298542/204153692-1d101198-bcec-4281-b9d9-9fb64200f490.jpg)

> Vista de las conexiones después de recibir corriente. 


![WhatsApp Image 2022-11-28 at 11 51 38 AM](https://user-images.githubusercontent.com/118290138/204347211-da21a1d4-a5bf-4d57-82c7-2732a0a777be.jpeg)

> Perspectivas del dispositivo. 
![WhatsApp Image 2022-11-28 at 11 51 38 AM (3)](https://user-images.githubusercontent.com/118290138/204347318-aa8abc7d-feb6-444e-8fa6-77eb4e07bdf7.jpeg)

![WhatsApp Image 2022-11-28 at 11 51 38 AM (1)](https://user-images.githubusercontent.com/118290138/204347392-832216bb-972a-4649-b587-030d341582ef.jpeg)

