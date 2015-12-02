O RFID MFRC522 é um módulo para Arduino  que é capaz de ler etiquetas através de RFID. RFID (_Radio Frequency IDentification_ ou Identificação por  Radiofrequência) é uma tecnologia que utiliza sinais de rádio e uma etiqueta (_tag_) RFID para leitura e gravação de dados. 

As etiquetas (ou tags) podem ser utilizadas para identificação de, por exemplo, pessoas, produtos, animais, automóveis, etc.

![O módulo RFID RC522 para Arduino é capaz de ler tags que operam na frequência de 13,56 Mhz, e suporta cartões do tipo Mifare1 S50, Mifare1 S70  Mifare Ultralight, Mifare Pro e Mifare DESFire.](http://image.dhgate.com/albu_509312433_00-1.0x0/s5q-mfrc-522-rc522-rfid-reader-ic-card-proximity.jpg)


O leitor RFID tem 8 pinos que seguem a seguinte sequência de ligação. Atenção à tensão de alimentação, que neste caso é de 3.3 volts
* Pino SDA ligado na porta 10 do Arduino
* Pino SCK ligado na porta 13 do Arduino
* Pino MOSI ligado na porta 11 do Arduino
* Pino MISO ligado na porta 12 do Arduino
* Pino NC – Não conectado
* Pino GND  ligado no pino GND do Arduino
* Pino RST ligado na porta 9 do Arduino
* Pino 3.3 – ligado ao pino 3.3 V do Arduino


A especificações desse componente pode são apresentadas no [datasheet](http://www.elecrow.com/download/MFRC522%20Datasheet.pdf).