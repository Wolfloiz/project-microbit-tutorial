### @diffs true
# Sistema Nervoso

## Passo 1
Neste tutorial, você irá utilizar o **Micro:bit** para simular os 
**sentidos humanos**. Usaremos o logotipo sensível ao toque para representar o 
**tato**, o sensor de luz para a **visão** e o sensor de som para a **audição**. 
Cada um dos sentidos irá nos retornar uma ação diferente que o Micro:bit é capaz 
de executar.

## Passo 2
Para começar, verifique se a **extensão** da Fuzzy Makers já está importada em 
seu MakeCode. Se não estiver, clique na aba ``||extensions:+ Extensões||``, 
copie o endereço **https://github.com/FuzzyMakers/pxt-fuzzyMakers**, cole-o no 
campo de pesquisa e selecione a biblioteca **Fuzzy Makers**.

## Passo 3
Vamos começar configurando a **sequência de inicialização** do Micro:bit. 
Para isso, acesse a aba ``||Basic:Básico||`` e arraste o bloco 
``||Basic:mostrar número (0)||`` para dentro do bloco ``||Basic:no iniciar||``. 
Caso o bloco ``||Basic:no iniciar||`` ainda não esteja no código, acesse a aba 
``||Basic:Básico||`` para adicioná-lo.

```blocks
basic.showNumber(0)
```

## Passo 4
Volte a aba ``||Basic:Básico||``  e posicione o bloco ``||Basic:pausa (ms) (100)||`` abaixo do 
bloco ``||Basic:mostrar número (0)||``, alterando de **100** para **1000** 
(1 segundo). Para finalizar, abra novamente a aba ``||Basic:Básico||`` e 
posicione o bloco ``||Basic:limpar tela||`` abaixo do bloco de pausa.

Essa sequência indica que o Micro:bit mostra número do código atual, que 
pode ser alterado conforme necessário, ajudando a garantir a inicialização e a 
transferência do código correto!

```blocks
basic.showNumber(0)
basic.pause(1000)
basic.clearScreen()
```

## Passo 5
Para a parte do código que representa o **tato** vamos utilizar o logotipo para 
mostrar uma mensagem quando tocado. Primeiro, acesse a aba ``||input:Entrada||`` 
e adicione o bloco ``||input:no logotipo pressionado||``.

```blocks
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
})
basic.showNumber(0)
basic.pause(1000)
basic.clearScreen()
```

## Passo 6
Em seguida, vá até a aba ``||basic:Básico||`` e selecione o bloco 
``||basic:mostrar string ("Olá!")||`` e posicione-o dentro do bloco 
``||input:no logotipo pressionado||``. Volte a aba ``||basic:Básico||`` e 
selecione o bloco ``||basic:limpar tela||``, posicionando-o abaixo do bloco 
``||basic:mostrar string ("Olá!")||``. 

Essa mensagem será exibida sempre que o logotipo for tocado!

**Obs.**: Remova o acento do a para que a mensagem seja exibida corretamente.

```blocks
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    basic.showString("Ola!")
    basic.clearScreen()
})
basic.showNumber(0)
basic.pause(1000)
basic.clearScreen()
```

## Passo 7
Para representar a **visão**, vamos utilizar a matriz de LEDs para mostrar uma 
animação. Primeiro, vá até a aba ``||basic:Básico||`` e selecione o laço 
``||basic:sempre||``, caso ele ainda não esteja no código.

```blocks
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    basic.showString("Ola!")
    basic.clearScreen()
})
basic.showNumber(0)
basic.pause(1000)
basic.clearScreen()
basic.forever(function () {
	
})
```

## Passo 8
Vá até a aba ``||logic:Lógica||`` e selecione o bloco condicional 
``||logic:se <verdadeiro> então||`` e posicione-o dentro do laço 
``||basic:sempre||``.

```blocks
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    basic.showString("Ola!")
    basic.clearScreen()
})
basic.showNumber(0)
basic.pause(1000)
basic.clearScreen()
basic.forever(function () {
    if (true) {
    	
    }
})
```

## Passo 9
Retorne à aba ``||logic:Lógica||`` e selecione o bloco comparador 
``||logic:<0 = 0>||``. Posicione-o dentro do bloco 
``||logic:se <verdadeiro> então||``, substituindo a palavra 
``||logic:<verdadeiro>||``.

```blocks
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    basic.showString("Ola!")
    basic.clearScreen()
})
basic.showNumber(0)
basic.pause(1000)
basic.clearScreen()
basic.forever(function () {
    if (0 == 0) {
    	
    }
})
```

## Passo 10
Agora, acesse a aba ``||input:Entrada||`` e clique em ``||input:nível de luz||``. 
Use-o para substituir o primeiro **0** do bloco comparador adicionado no passo 
anterior. Em seguida, altere o segundo **0** para **200** e o sinal de 
``||logic:= (igual)||`` para ``||logic:> (maior)||``. 

Esse valor é a **intensidade da luz** captada pelo sensor de luz do Micro:bit.

```blocks
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    basic.showString("Ola!")
    basic.clearScreen()
})
basic.showNumber(0)
basic.pause(1000)
basic.clearScreen()
basic.forever(function () {
    if (input.lightLevel() > 200) {
    	
    }
})
```

## Passo 11
Agora, iremos criar uma animação que irá responder ao ``||input:nível de luz||``. 
Para isso, acesse a aba ``||basic:Básico|``, selecione o bloco 
``||basic:mostrar ícone [♡]||`` e encaixe-o dentro do bloco 
``||logic: se... então||``.

```blocks
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    basic.showString("Ola!")
    basic.clearScreen()
})
basic.showNumber(0)
basic.pause(1000)
basic.clearScreen()
basic.forever(function () {
    if (input.lightLevel() > 200) {
        basic.showIcon(IconNames.Heart)
    }
})
```

## Passo 12
Duplique o bloco ``||basic:mostrar ícone||`` utilizando o botão direito do 
mouse e altere o ícone de **coração grande** para o ícone de **coração pequeno**, 
posicionando-o abaixo do bloco ``||basic:mostrar ícone [♡]||``. Em seguida, 
retorne ao menu ``||basic:Básico|`` e acrescente um bloco ``||basic:limpar tela||`` 
abaixo do bloco anterior. 

Agora sempre que o nível de luz estiver maior que 200, a animação de um 
**coração batendo** aparecerá na Matriz de LEDs do Micro:bit!

```blocks
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    basic.showString("Ola!")
    basic.clearScreen()
})
basic.showNumber(0)
basic.pause(1000)
basic.clearScreen()
basic.forever(function () {
    if (input.lightLevel() > 200) {
        basic.showIcon(IconNames.Heart)
        basic.showIcon(IconNames.SmallHeart)
        basic.clearScreen()
    }
})
```

## Passo 13
Por último, vamos fazer a representação da **audição**. Acesse novamente a aba 
``||logic:Lógica||``, selecione outro bloco ``||logic:se <verdadeiro> então||`` 
e posicione-o dentro do laço ``||basic:sempre||``, logo abaixo do bloco 
condicional anterior.

```blocks
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    basic.showString("Ola!")
    basic.clearScreen()
})
basic.showNumber(0)
basic.pause(1000)
basic.clearScreen()
basic.forever(function () {
    if (input.lightLevel() > 200) {
        basic.showIcon(IconNames.Heart)
        basic.showIcon(IconNames.SmallHeart)
        basic.clearScreen()
    }
    if (true) {
    	
    }
})
```

## Passo 14
Retorne à aba ``||logic:Lógica||`` e selecione o bloco comparador 
``||logic:<0 = 0>||``. Posicione-o dentro do bloco 
``||logic:se <verdadeiro> então||``, substituindo a palavra 
``||logic:<verdadeiro>||``.

```blocks
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    basic.showString("Ola!")
    basic.clearScreen()
})
basic.showNumber(0)
basic.pause(1000)
basic.clearScreen()
basic.forever(function () {
    if (input.lightLevel() > 200) {
        basic.showIcon(IconNames.Heart)
        basic.showIcon(IconNames.SmallHeart)
        basic.clearScreen()
    }
    if (0 == 0) {
    	
    }
})
```

## Passo 15
Agora, acesse a aba ``||input:Entrada||`` e clique em ``||input:nível de som||``. 
Use-o para substituir o primeiro **0** do bloco comparador adicionado no passo 
anterior. Em seguida, altere o segundo **0** para **175** e o sinal de 
``||logic:= (igual)||`` para ``||logic:> (maior)||``. 

Esse valor é a **intensidade do som** captado pelo sensor de som do Micro:bit.

```blocks
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    basic.showString("Ola!")
    basic.clearScreen()
})
basic.showNumber(0)
basic.pause(1000)
basic.clearScreen()
basic.forever(function () {
    if (input.lightLevel() > 200) {
        basic.showIcon(IconNames.Heart)
        basic.showIcon(IconNames.SmallHeart)
        basic.clearScreen()
    }
    if (input.soundLevel() > 175) {
    	
    }
})
```

## Passo 16
Agora, iremos emitir um som que irá responder ao ``||input:nível de som||``. 
Para isso, acesse a aba ``||music:Música||``, selecione o primeiro bloco 
``||music:jogar (risadinha) até o fim||`` e encaixe-o dentro do segundo bloco 
``||logic:se... então||``.

```blocks
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    basic.showString("Ola!")
    basic.clearScreen()
})
basic.showNumber(0)
basic.pause(1000)
basic.clearScreen()
basic.forever(function () {
    if (input.lightLevel() > 200) {
        basic.showIcon(IconNames.Heart)
        basic.showIcon(IconNames.SmallHeart)
        basic.clearScreen()
    }
    if (input.soundLevel() > 175) {
        music.play(music.builtinPlayableSoundEffect(soundExpression.giggle), music.PlaybackMode.UntilDone)
    }
})
```

## Passo 17
**Pronto!** Agora você já pode carregar seu código para o Micro:bit e testar os 
sentidos na estrutura de blocos de montar que foi montada. Utilize a lâmpada de 
dica para conferir o seu código e lembre-se de transferir o código com o Micro:bit 
fora da Placa de Expansão, para evitar erros. 

```blocks
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    basic.showString("Ola!")
    basic.clearScreen()
})
basic.showNumber(0)
basic.pause(1000)
basic.clearScreen()
basic.forever(function () {
    if (input.lightLevel() > 200) {
        basic.showIcon(IconNames.Heart)
        basic.showIcon(IconNames.SmallHeart)
        basic.clearScreen()
    }
    if (input.soundLevel() > 175) {
        music.play(music.builtinPlayableSoundEffect(soundExpression.giggle), music.PlaybackMode.UntilDone)
    }
})
```

```package
fuzzyBot=github:FuzzyMakers/pxt-fuzzyMakers
```