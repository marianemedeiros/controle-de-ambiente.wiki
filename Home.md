#Introdução
[Internet das Coisas (IoT)](Internet das Coisas) é uma rede de objetos físicos exclusivamente identificáveis, também chamados de "coisas", incorporada com eletrónicos, softwares, sensores e conectividade que permita alcançar um melhor serviço através da troca de dados entre os dispositivos. 

Um microcontrolador portanto, é um conjunto de componentes físicos, contendo memória e periféricos de entrada e saída, que pode ser programado para uma função específica. Os microcontroladores diferem-se dos microprocessadores pois integram elementos adicionais em sua estrutura interna, como memória de leitura e escrita, dispositivos periféricos como conversores analógico/digitais, entre outros.

Outro conceito importante é o de sensores/atuadores. Um sensor transforma uma grandeza física, como por exemplo a umidade, em um sinal elétrico. Enquanto que um atuador faz o caminho inverso, transformando um sinal elétrico em uma grandeza física, como o movimento ou calor, por exemplo.

Pimatic é um framework de automação residencial que é executado em Node.js. Ele fornece uma plataforma extensível comum para controle de casa e tarefas de automação.

##Metas
1. Criar um dispositivo para identificação de usuário, para tal utilizamos um sensor de identificação.
2. Criar um dispositivo que dado a identificação feita no passo anterior transmita para o ar condicionado o comando de ligar na temperatura desejada pelo usuário.
3. Criar dispositivo que permita a retransmissão de dados coletados.
4. Criar dispositivo que colete dados transmitidos pelos dispositivos e que transmita os dados para um servidor.

#Organização
Este trabalho está organizado da seguinte forma, na proxima seção tem-se os métodos utilizados para desenvolver este trabalho, contendo o modelo conceitual, modelo instrucional e outros modelos, além de descrever os hardwares e softwares necessários para implantação deste trabalho. Em seguida tem-se os resultados deste trabalho, seguido pelas conclusões.

#Objetivo
O objetivo deste trabalho é desenvolver um sistema de identificação de usuários (professores) e ativação automática do ar-condicionado.

##Métodos
Nesta seção o método utilizado no desenvolvimento deste trabalho é descrita da seguinte maneira. A priori, características do projeto, tais como o modelo conceitual, o modelo instrucional e os dispositivos (Hardware e Software) são apresentados. Em seguida, detalhes da montagem, tanto do hardware, como do software são abordados. A forma de implantar estes ao sistema é discorrido na seção seguinte. Por fim na última seção descrevemos sobre a plataforma web Pimatic utilizada para disponibilizar os dados.

* [Características do Projeto](Projeto)
* [Instruções para montagem](InstruçõesMontagem)
* [Instruções para implantação do sistema](ImplantaçãoSistema)

# Conclusões
Neste trabalho, desenvolvemos um sistema que utiliza hardwares e softwares livres e/ou de baixo custo para identificar pessoas e ativar ar condicionado automaticamente.

Este sistema contou com três nós sensores que coletam dados e os enviam ao repetidor ou diretamente ao gateway via transmissão sem fio. Enquanto que o gateway envia os dados recebidos do repetidor ao computador central via comunicação serial. Por fim, os dados são salvos na plataforma web Pimatic.