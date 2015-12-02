#Nó Janela

Este nó recebe esse nome pois é o responsável por controlar a janela, ou seja, vai abrir e fechar a janela. Para um experimento real o interessante é fazer uma automatização utilizando relé, no qual o relé controla um motor que faz o ato de abrir e fechar a janela. 

Para esse experimento nós iremos representar o motor e o relé com um [LED](LED). Quando o LED produzir um sinal luminoso representa que a janela deve ficar aberta, se o LED não produzir sinal significa que a janela deve ficar fechada.


##Recursos
Os recursos físicos necessários para a criação do Nó Janela neste projeto são descritos abaixo:

- 01 [Arduino](Arduino)
- 01 [LED](LED)
- 01 Módulo [NRF24L01](nRF24L01)
- 10 Conectores
- 01 Resistor
- 01 [Protoboard](Protoboard)


##Esquemático

O esquemático a seguir ilustra a configuração física necessária. 
![Esquema do Nó Janela](https://github.com/marianemedeiros/controle-de-ambiente/blob/master/images/led_bb.png)


Podemos resumir as configurações físicas da seguinte maneira:
- Para o LED:
   - DATA (Amarelo): Arduino 3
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
O [código do nó janela](https://github.com/marianemedeiros/controle-de-ambiente/blob/master/codigos/noJanela_4/noJanela_4.ino) escrito na linguagem wiring, é utilizado para configurar o Arduino como nó sensor, utilizando a biblioteca do mysensors, para enviar a temperatura do usuário e também envia uma mensagem para o nó [nó infravermelho](Nó infravermelho) contendo a TRAVA, que simboliza se a janela está aberta ou fechada.


Na função setup, o nó é inicializado com o ID definido no MySensors e se identifica como um atuador relay para o controlador. Na função loop (o loop principal do programa), na função loop é feita uma chamada da função gw.process(), que é para a biblioteca MySensors realizar as rotinas necessárias para a comunicação. A função
incomingMessage é resposável por receber a mensagem para ligar e desligar o relay. Quando o relay muda de estado é mandando uma mensagem para o [nó infravermelho](Nó infravermelho) ativando e desativando a trava.