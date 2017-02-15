# 8x LED's Endereçaveis ws2812b
Os LED's RGB endereçaveis possuem um circuito lógico interno, que recebe um sinal serial e gera os componentes R, G e B automaticamente. Esses LED's foram usados para criar a imagem no display.
![https://github.com/carlos-sa/povino/blob/master/images/ws2812b.jpg](https://github.com/carlos-sa/povino/blob/master/images/ws2812b.jpg)
Para controlar os LED's foi utilizada uma biblioteca pronta para o arduino, disponível em:[https://github.com/adafruit/Adafruit_NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel)

# Estrutura em formato H
A estrutura utilizada foi feita através do software 123d design ([http://www.123dapp.com/design](http://www.123dapp.com/design)) e impressa com a ajuda de uma impressora 3D em PLA.

# Motor DC
Foi utilizado um motor DC comum de 12V para girar a estrutura.

# Suporte para o motor
Para dar peso ao motor, foi utilizada uma lata de achocolatado preenchida com pedras.

# Arduino Nano
Utilizado para controlar os LED's, formando assim a imagem desejada.
![https://github.com/carlos-sa/povino/blob/master/images/nano.jpg](https://github.com/carlos-sa/povino/blob/master/images/nano.jpg)

# Emissor/Receptor infravermelho
Foram utilizados um par de Emissor e Receptor infravermelho para criar um sensor de posição, que identifica qual o momento para iniciar a reproduzir as imagens no display.
![https://github.com/carlos-sa/povino/blob/master/images/Emissor-receptor.png](https://github.com/carlos-sa/povino/blob/master/images/Emissor-receptor.png)

# Bateria 9V
Foi utilizada uma bateria de 9 Volts a parte do circuito do motor para alimentar os LED's e o arduino, pois como a estrutura gira, é inviavel utilizar fios vindos da fonte.

# Outros materiais
* Chave Liga/Desliga
* Capacitor 100 uF
* Fonte 12 volts
* Caixa para bateria de 9 volts