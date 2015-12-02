#Introdução
[Internet das Coisas (IoT)](Internet das Coisas) é uma rede de objetos físicos exclusivamente identificáveis, também chamados de "coisas", incorporada com eletrônicos, softwares, sensores e conectividade que permita alcançar um melhor serviço através da troca de dados entre os dispositivos. 

Um [microcontrolador](Microcontroladores) é um conjunto de componentes físicos, contendo memória e periféricos de entrada e saída, que pode ser programado para uma função específica. Os [microcontroladores](Microcontroladores) diferem-se dos microprocessadores pois integram elementos adicionais em sua estrutura interna, como memória de leitura e escrita, dispositivos periféricos como conversores analógico/digitais, entre outros.

Outro conceito importante é o de [sensores](Sensores) e [atuadores](Atuadores). Um sensor transforma uma grandeza física, como por exemplo a umidade, em um sinal elétrico. Enquanto que um [atuador](Atuadores) faz o caminho inverso, transformando um sinal elétrico em uma grandeza física, como o movimento ou calor, por exemplo.

[Pimatic](Pimatic) é um framework de automação residencial que é executado em Node.js. Ele fornece uma plataforma extensível comum para controle de casa e tarefas de automação. Neste trabalho utilizamos também a [MySensors](MySensors), uma API que possibilita a construção de uma rede de sensores de baixo custo. Além disso, essa API fornece ferramentas para gerenciar e analisar os dados dos sensores. A biblioteca facilita a implementação por possuir muitos exemplos e abstrair protocolos de comunicação entre os nós da rede.


#Objetivo
O objetivo deste trabalho é desenvolver um sistema de identificação de usuários (professores) e ativação automática do ar-condicionado, criando assim um ambiente inteligente com componentes de [IoT](Internet das Coisas).

##Metas
1. Criar um dispositivo para identificação de usuário, para tal utilizamos um [sensor de identificação RFID](Nó Sensor RFID) que a partir de etiquetas com um ID é possível identificar o usuário.
2. Criar um dispositivo que dado a identificação feita no passo anterior transmita, através de um emissor infravermelho, para o ar-condicionado comandos de ligar temperatura desejada pelo usuário e também para desligar quando sair da sala.
3. Criar dispositivo que permita a retransmissão de dados coletados.
4. Criar dispositivo que colete dados transmitidos pelos dispositivos e que transmita os dados para um servidor.

##Métodos

A elaboração do projeto dá-se de acordo com as configurações desejadas para o ambiente inteligente criado, ou seja, uma sala com controle de temperatura e acesso autorizado. A aplicação consisti na construção de módulos sensores para coleta de informação do ambiente e disponibilização das informações com o objetivo de realizar o controle de temperatura automatizado da sala. Uma característica essencial em IoT é a capacidade dos dispositivos se comunicarem, direto ou indiretamente, com a internet. Uma arquitetura típica para isso consiste em uma construção de uma rede de dispositivos IoT com uma [unidade de controle](Unidade de controle) como dispositivo central, [sensores](Sensores), [atuadores](Atuadores) e [módulos de comunicação](Módulos de comunicação). O dispositivo central, neste caso, é encarregado da comunicação com a internet. 

Para facilitar a construção de uma rede de sensores de baixo custo é utilizado uma API chamada [MySensors](MySensors), está API fornece ferramentas para gerenciar e analisar os dados dos sensores. 

![Figura 1: Visão geral do projeto](https://github.com/marianemedeiros/controle-de-ambiente/blob/master/images/DiagramaIot.png)

Utilizando a API e as plataformas descritas é possível configurar uma infraestrutura para a rede Iot, como ilustra a figura acima. A rede implementada neste trabalho é constituída por três componentes: [controlador](Controlador), [_gateway_](Gateway) e nós sensores e atuadores. 

Na Figura 1 podemos observar que o controlador está conectado ao _gateway_ e a Internet, diferentemente dos outros nós esse componente de rede necessita de maior poder de processamento e deve ser [implementado](Controlador) em hardware mais robusto, como [Raspberry Pi](Raspberry Pi), BeagleBone ou Desktop. Neste trabalho [implementamos o controlador em um desktop](Implementação do Controlador).

A [implementação do gateway](Gateway) é necessária para a ligação entre o controlador e os demais nós da rede. Ele traduz as mensagens do rádio para um protocolo que pode se entendido pelo controlador.

No ambiente simulado nesse projeto é desejável saber a temperatura interna da sala, para isso [implementamos um nó com sensor de temperatura e umidade](Implementação DTH11) (DTH11). Esse nó pode ser identificado na figura pelo id 1.  

É [implementado um nó para identificação do usuário](Implementação nó RFID), esse nó é identificado na rede pelo id 2 como pode ser observado na figura da infraestrutura da rede. Esse nó utiliza um leitor [RFID](RFID MFRC522), nessa estrutura também é presente um nó atuador para controlar o ar condicionado. Esses dois nós se comunicam diretamente passando mensagens contendo o ID do usuário.    

Após a construção do dispositivo que dado a identificação transmita para o ar condicionado o comando de ligar na temperatura desejada pelo usuário. Esse nó é identificado pelo id 3 e utiliza um led infravermelho para realizar a comunicação com o ar condicionado, para detalhes da implementação desse consulte a página de [implementação do nó infravermelho](Nó infravermelho).

O sistema deve ser capaz de controlar o ar condicionado e uma janela. Esse controle deve ser realizado com base nos dados obtidos por sensores de internos, externos e na temperatura ideal desejada pelo usuário. Dessa forma o sistema deve ser inteligente para verificar a necessidade de ligar o ar condicionado ou abrir a janela, como exemplo se a temperatura externa estiver inferior a temperatura desejada, então a janela deverá ser aberta e ar condicionado desligado. O nó responsável pelo funcionamento da janela e representado pelo id 4 e pode se comunicar diretamente com o nó infravermelho. Para a implementação desse nó consulte a pagina [implementação do nó janela](Nó Janela).

O ultimo nó implementado é representado pelo id 5 e responsável por coletar informações de temperatura e umidade externa. Esse nó utiliza um sensor DTH11 e a sua implementação é idêntica a implementação do nó com id 1 e pode ser visualizada [aqui](Implementação DTH11). 

Visto que para um correto funcionamento da rede é necessário a implementação de todos os nós, pois estes coletam informações necessárias do ambiente para que atuadores possam controlar a sala de forma inteligente. Para mais detalhes pode-se consultar a página [instruções de montagem](Instruções Montagem), na qual a estrutura do projeto está descrita em tópicos.

#Detalhes do projeto

Para a realização deste projeto, diversos componentes são necessários. A seguir, os recursos de projeto, hardware e software são listados, suas funções específicas e preços são descritas. 

* [Modelo Conceitual](Conceitual)
* [Modelo Instrucional](Instrucional)
* [Metadados](MetaDados)

##Hardware
Os componentes de hardware utilizados:
* [Arduino Uno R3](Arduino) 
* [Sensor de Temperatura e Umidade](Nó Sensor DHT11) [(DHT11)](DHT11)
* [Tranceptor Wireless (nRF24L01)](nRF24L01)
* [Raspberry Pi (Modelo B)](RaspberryPi)

##Software
* [MySensors](MySensors)
* [Pimatic](Pimatic)

##Custos
Segue a tabela com o custo médio dos produtos utilizados neste projeto.

| Produto | Quantidade | Preço Médio Unitario | Preço Médio Total |
| :-: | :-: | :-: | :-: |
| Arduino Uno | 5 |  R$ 38,00 | R$ 190,00 | 
| Cabo HDMI | 1 | R$ 11,00 | R$ 11,00 |
| Cartão SD (4GB) | 1 | R$ 14,00 | R$ 14,00 |
| Jumpers (Pacote com 40) | 1 | R$ 13,50 | R$ 13,50 |
| Raspberry Pi Modelo B | 1 | R$ 94,00 | R$ 94,00 |
| Sensor de Luminosidade (LDR) | 1 | R$ 0,80 | R$ 0,80 |
| Sensor de Presença (HC-SR501) | 1 | R$ 5,50 | R$ 5,50 |
| Sensor de Temperatura e Umidade (DHT11) | 1 | R$ 4,00 | R$ 4,00 |
| Teclado USB | 1 | R$ 16,00 | R$ 16,00 |
| Tranceptor wireless nRF24L01+ | 5 | R$ 12,00 | R$ 60,00 |

O custo médio total dos produtos resulta em torno de R$ 408,00, viabilizando a realização do projeto. Os produtos podem ser encontrados em sites brasileiros e estrangeiros. Alguns destes são mostrados abaixo:

* [AliExpress](www.aliexpress.com)
* [Balão da Informatica](https://www.balaodainformatica.com.br/)
* [eBay](http://www.ebay.com/)
* [HU Infinito](http://www.huinfinito.com.br)
* [Rlrobotics](http://www.rlrobotics.ind.br/)
* [WebTronico](http://www.webtronico.com/)

Para compras estrangeiras, o custo pode ser mais baixo, contudo o tempo de entrega pode ser mais alto.

# Conclusões
Neste trabalho, desenvolvemos um sistema que utiliza hardwares e softwares livres e/ou de baixo custo para identificar pessoas e ativar ar condicionado automaticamente.