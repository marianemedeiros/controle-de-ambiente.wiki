#Introdução
[Internet das Coisas (IoT)](Internet das Coisas) é uma rede de objetos físicos exclusivamente identificáveis, também chamados de "coisas", incorporada com eletrônicos, softwares, sensores e conectividade que permita alcançar um melhor serviço através da troca de dados entre os dispositivos. 

Um [microcontrolador](Microcontroladores) é um conjunto de componentes físicos, contendo memória e periféricos de entrada e saída, que pode ser programado para uma função específica. Os [microcontroladores](Microcontroladores) diferem-se dos microprocessadores pois integram elementos adicionais em sua estrutura interna, como memória de leitura e escrita, dispositivos periféricos como conversores analógico/digitais, entre outros.

Outro conceito importante é o de [sensores](Sensores) e [atuadores](Atuadores). Um sensor transforma uma grandeza física, como por exemplo a umidade, em um sinal elétrico. Enquanto que um [atuador](Atuadores) faz o caminho inverso, transformando um sinal elétrico em uma grandeza física, como o movimento ou calor, por exemplo.

[Pimatic](Pimatic) é um framework de automação residencial que é executado em Node.js. Ele fornece uma plataforma extensível comum para controle de casa e tarefas de automação.

##Metas
1. Criar um dispositivo para identificação de usuário, para tal utilizamos um sensor de identificação.
2. Criar um dispositivo que dado a identificação feita no passo anterior transmita para o ar condicionado o comando de ligar na temperatura desejada pelo usuário.
3. Criar dispositivo que permita a retransmissão de dados coletados.
4. Criar dispositivo que colete dados transmitidos pelos dispositivos e que transmita os dados para um servidor.

#Objetivo
O objetivo deste trabalho é desenvolver um sistema de identificação de usuários (professores) e ativação automática do ar-condicionado, criando assim um ambiente inteligente com componentes de [IoT](Internet das Coisas).

##Métodos

A elaboração do projeto dá-se de acordo com as configurações desejadas para o ambiente inteligente criado, ou seja, uma sala com controle de temperatura e acesso autorizado. A aplicação consisti na construção de módulos sensores para coleta de informação do ambiente e disponibilização das informações com o objetivo de realizar o controle de temperatura automatizado da sala. Uma característica essencial em IoT é a capacidade dos dispositivos se comunicarem, direto ou indiretamente, com a internet. Uma arquitetura típica para isso consiste em uma construção de uma rede de dispositivos IoT com uma [unidade de controle](Unidade de controle) como dispositivo central, [sensores](Sensores), [atuadores](Atuadores) e [módulos de comunicação](Módulos de comunicação). O dispositivo central, neste caso, é encarregado da comunicação com a internet. 

Para facilitar a construção de uma rede de sensores de baixo custo é utilizado uma API chamada [MySensors](MySensors), está API fornece ferramentas para gerenciar e analisar os dados dos sensores. 

![Figura 1: Visão geral do projeto](https://github.com/marianemedeiros/controle-de-ambiente/blob/master/images/DiagramaIot.png "Diagrama de IoT")

Utilizando a API e as plataformas descritas é possível configurar uma infraestrutura para a rede Iot, como ilustra a Figura X. A rede implementada neste trabalho é constituída por três componentes: [controlador](Controlador), [_gateway_](Gateway) e nós  sensores e atuadores. 

Na Figura 1 podemos observar que o controlador está conectado ao gateway e a Internet, diferentemente dos outros nós esse componente de rede necessita de maior poder de processamento e deve ser [implementado](Controlador) em hardware mais robusto, como [Raspberry Pi](Raspberry Pi), BeagleBone ou Desktop.

A [implementação do gateway](Gateway) é necessária para a ligação entre o controlador e os demais nós da rede. Ele traduz as mensagens do rádio para um protocolo que pode se entendido pelo controlador.

A infraestrutura da rede possui um nó responsável pela identificação do usuário, a implementação desse nó utiliza um leitor [RFID](RFID MFRC522), nessa estrutura também é presente um nó atuador para controlar o ar condicionado. Esses dois nós se comunicam diretamente passando mensagens contendo o ID do usuário.   

Exitem a presença de um nó sensor para o monitoramento da temperatura externa, esse nó é implementado utilizando um sensor [DHT11](DHT11).


# Conclusões
Neste trabalho, desenvolvemos um sistema que utiliza hardwares e softwares livres e/ou de baixo custo para identificar pessoas e ativar ar condicionado automaticamente.

