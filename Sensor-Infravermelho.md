#Sensor infravermelho
##Recursos
Os recursos físicos necessários para a criação de um sensor infravermelho neste projeto são descritos abaixo:

- 01 Arduino
- 01 Sensor [Infravermelho](https://github.com/marianemedeiros/solar-station/wiki/Infravermelho)
- 01 Módulo NRF24L01
- xx Conectores

##Esquemático
O esquemático a seguir ilustra a configuração física necessária.
![sensor-infravermelho](https://github.com/marianemedeiros/controle-de-ambiente/blob/master/images/gateway_infraRed.png)

Podemos resumir as configurações físicas da seguinte maneira:
+ Para o Módulo HC-SR501:
    + VCC (Vermelho): Arduino 5V
    + DATA (Verde): Arduino 3
    + GND (Preto): Arduino GND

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
O [código do sensor de temperatura e umidade](https://github.com/marcoosrs/solar-station/blob/master/sketchs/sensor_umidade_temperatura.ino), escrito na linguagem wiring, é utilizado para configurar o arduino como nó sensor, utilizando a biblioteca do mysensors, e fazer a leitura do sensor DHT11 (sensor de temperatura e humidade). Demais explanações são dadas logo abaixo.

Na função setup, o nó é inicializado com o ID definido no MySensors e os sensores de temperatura e umidade são registrados como nós filhos do dispositivo. Na função loop (o loop principal do programa), uma espera inicial é dada com o valor minimo de espera do sensor DHT11 (aproximadamente 6 segundos), e então a leitura de temperatura é realizada. Caso a temperatura foi alterada desde a ultima leitura, seus novos dados são enviados ao gateway e à porta serial. A umidade é lida logo em seguida e o mesmo procedimento é aplicado. Por fim o dispositivo dorme por alguns milisegundos com o intuito de preservar energia.

Desta forma, este nó sensor será disposto na unidade solar e suas leituras serão realizadas a cada 30 segundos e as informações enviadas ao gateway para posterior processamento.
    

