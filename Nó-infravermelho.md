#Nó infravermelho
##Recursos
Os recursos físicos necessários para a criação de um sensor infravermelho neste projeto são descritos abaixo:

- 01 [Arduino](Arduino)
- 01 Sensor [Infravermelho](Infravermelho)
- 01 Módulo [NRF24L01] (NRF24L01)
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
[código Infravermelhor](https://github.com/marianemedeiros/controle-de-ambiente/blob/master/codigos/noIR_3/noIR_3.ino), como funciona.


O código do [código Infravermelhor](https://github.com/marianemedeiros/controle-de-ambiente/blob/master/codigos/noIR_3/noIR_3.ino) escrito na linguagem wiring, é utilizado para configurar o Arduino como nó sensor e atuador, utilizando a biblioteca do mysensors, para enviar a temperatura ideal para o controlador e para realizar o gerenciamento do ar-condicionado de acordo com o ID recebido pelo [nó sensor RFID](Nó Sensor RFID).
A função sendraw é responsável por enviar a mensagem para o ar-condicionado (pelo infravermelho), ela utiliza a biblioteca IRSender para enviar tal mensagem. A função gerenciaAr() é responsável por armazenar as mensagens do ar-condicionado, contendo, por exemplo, a temperatura ideal de cada usuário registrado, ou seja, os cartões válidos contidos no nó [Nó Sensor RFID](Nó Sensor RFID). A função incomingMessage é responsável por receber mensagens dos nós [Nó Janela](Nó Janela) que gerencia a trava e do nó [Nó Sensor RFID](Nó Sensor RFID) que possui o ID do usuário.