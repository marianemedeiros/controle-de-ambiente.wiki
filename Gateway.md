O gateway é responsável pela ligação entre o controlador e os demais nós da rede. Ele traduz as mensagens do rádio para um protocolo que pode ser entendido pelo controlador. A imagem abaixo demonstramos o esquemático do Gateway implementado para este projeto.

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

No [código do Gateway](), na funçao setup, o arduino é inicializado como gateway. Na função loop (loop principal do programa) o  gateway espera a mensagem destinada a ele e envia para interface serial. A função serialEvent é chamada toda vez ao término da função loop e caso haja dados na porta serial, populando assim a variável ‘inputString’ para ser enviada para o atuador.