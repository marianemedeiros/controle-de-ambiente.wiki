#Nó infravermelho
##Recursos
Os recursos físicos necessários para a criação de um sensor infravermelho neste projeto são descritos abaixo:

- 01 [Arduino](https://github.com/marianemedeiros/controle-de-ambiente/wiki/Arduino)
- 01 Sensor [Infravermelho](https://github.com/marianemedeiros/controle-de-ambiente/wiki/DHT11)
- 01 Módulo [NRF24L01] (https://github.com/marianemedeiros/controle-de-ambiente.wiki.git)
- 09 Conectores
- 01 [Protoboard](Protoboard)

##Esquemático
O esquemático a seguir ilustra a configuração física necessária.
![sensor-infravermelho](https://github.com/marianemedeiros/controle-de-ambiente/blob/master/images/gateway_infraRed.png)

Podemos resumir as configurações físicas da seguinte maneira:
- Para o receptor Infravermelho:
   - DATA (Branco): Arduino 3
   - GND (Preto): Arduino GND
   - Resistor de 100 ohms

- Para o Módulo NRF24L01:
  - GND (Preto): Arduino GND
  - VCC (Vermelho): Arduino 3.3V
  - CE  (Laranja): Arduino 9
  - CSN (Amarelo) : Arduino 10
  - SCK (Verde): Arduino 13
  - MOSI (Azul): Arduino 11  
  - MISO (Roxo): Arduino 12
  - IRQ (Desconectado)

##Código
Explicar o [código Infravermelhor](https://github.com/marianemedeiros/controle-de-ambiente/blob/master/codigos/noIR_3/noIR_3.ino), como funciona.