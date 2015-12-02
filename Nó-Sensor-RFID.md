#Nó Sensor RFID
##Recursos
Os recursos físicos necessários para a criação de um sensor de umidade e temperatura neste projeto são descritos abaixo:

   - 01 [Arduino](Arduino)
   - 01 Sensor [RFID MFRC522](RFID MFRC522)
   - 01 Módulo [NRF24L01](NRF24L01)
   - 22 Conectores
   - 02 [LED](LED)
   - 01 [Protoboard](Protoboard)

##Esquemático

O esquemático a seguir ilustra a configuração física necessária.

![](https://github.com/marianemedeiros/controle-de-ambiente/blob/master/images/gateway_RFID.png)

Podemos resumir as configurações físicas da seguinte maneira:
- RFID
  - SDA (Amarelo): Arduino 6
  - SCK (Verde): Arduino 13
  - MOSI (Azul): Arduino 11
  - MISO (Roxo): Arduino 12
  - IRQ  Não Conectado
  - GND (Preto): Arduino GND
  - RST (Laranja): Arduino 5
  - VCC (Vermelho): Arduino 3,3V
  - LED (VERDE): Arduino 4
  - LED VERMELHO: marron - 3

- RF
  - VCC (Vermelho): Arduino 3,3V
  - GND (Preto): Arduino GND
  - CSN (Amarelo): Arduino 10
  - CE: laranja - Arduino 9
  - MOSI: Azul - Arduino 11
  - SLK: Verde - Arduino 13
  - IRQ: Cinza - Arduino 2
  - MISO: Roxo - Arqduino 12 

##Código
O [código do sensor de sensor de RFID](https://github.com/marianemedeiros/controle-de-ambiente/blob/master/codigos/noRFID_2/noRFID_2.ino), escrito na linguagem wiring,....
