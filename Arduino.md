#Arduino
O [Arduino](https://www.arduino.cc/) é uma plataforma de prototipagem eletrônica de hardware livre lançada em 2005. O projeto Arduino nasceu no Ivrea Interaction Design Institute como uma ferramenta fácil para prototipagem rápida, destinado a estudantes sem conhecimento aprofundado em eletrônica e programação. A plataforma Arduino possue um ambiente integrado de desenvolvimento (IDE) para a programação e para gravar códigos na placa. A [IDE Arduino](https://www.arduino.cc/en/Main/Software) possui suporte para Linux, Mac e Windows.

As placas consistem em pinos analógicos e digitais juntamente com uma porta USB para entrada e saída de dados e podem ser combinados com diversas placas de expansão (_shields_) para aumentar suas funcionalidades. A plataforma aberta permite que os componentes do Arduino possam ser comprados em separado para sua montagem, conforme sua especificação. 

Existem diversas placas de hardware Arduino, sendo a mais comum a [Arduino Uno](Arduino Uno). As placas diferem basicamente no microcontrolador embutido, no número de entras/saídas, na frequência de processamento e entre outras configurações. Neste trabalho utilizamos como hardware para implementação dos nós sensores e nó gateway a placa Arduino Uno, podendo dizer que o Arduino é a peça chave para este trabalho.


##Software
Para programação no arduino, utiliza-se a linguagem Wiring. O ambiente de programação oferece recursos que facilitam a criação de aplicações e sua gravação no dispositivo.

Os projetos (_Sketches_) são escritos na linguagem Wiring e salvos com a extensão `.ino`, possuem a estrutura:
```C
//Inclusão de bibliotecas 
#include ...
 
//Declaração de variáveis  

void setup() {...}   
void loop () {...}  

//Funções auxiliares
```  
A função _setup()_ é o código de inicialização dos componentes, enquanto a função _loop_ é o laço principal do programa, que contém o código que será executado repetidamente.

[Sketches de exemplo](https://www.arduino.cc/en/Tutorial/Sketch) podem ser reproduzidos para o aprendizado e a referência da linguagem é encontrada no [site](https://www.arduino.cc/en/Reference/HomePage).