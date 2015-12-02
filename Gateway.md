O gateway é responsável pela ligação entre o controlador e os demais nós da rede. Ele traduz as mensagens do rádio para um protocolo que pode ser entendido pelo controlador.
O transmissor e receptor de rádio utilizado foi o [nRF24L01](nRF24L01). A imagem abaixo demonstramos o esquemático  do Gateway implementado para este projeto.

![Gateway](https://github.com/marianemedeiros/controle-de-ambiente/blob/master/images/gateway.png)

Podemos resumir as configurações físicas da seguinte maneira:

- Para o Módulo Gateway:
  - GND (Preto): Arduino GND
  - VCC (Vermelho): Arduino 3.3V
  - CE  (Laranja): Arduino 9
  - CSN (Amarelo) : Arduino 10
  - SCK (Verde): Arduino 13
  - MOSI (Azul): Arduino 11  
  - MISO (Roxo): Arduino 12
  - IRQ (Desconectado)

###Implementação Gateway

No [código do Gateway](https://github.com/marianemedeiros/controle-de-ambiente/blob/master/codigos/SerialGateway/SerialGateway.ino), TODO explicar o código do gateway.