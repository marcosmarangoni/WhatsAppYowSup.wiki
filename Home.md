# Yowsup

Yowsup funciona por meio de camadas, cada uma tendo uma função. Elas são armazenadas em uma pilha.
Quando vamos de baixo para cima estamos recebendo uma mensagem.
Quando vamos de cima para baixo estamos enviando uma mensagem.

YowLayer
This is the base class for all Yowsup layers. A layer should implement at least a send method and a receive method. The receive method is called for data coming from the layer below, and the send method is called for data coming from the layer above.

YowLayer

Here is an example pass-through layer that you can place anywhere in the stack and it just passes through the data it gets from above and below:

All credits to:

[tgalal](https://github.com/tgalal)

[CODeRUS](https://github.com/CODeRUS)

[mgp25](https://github.com/mgp25)

[https://github.com/SikiFn](SikiFn)

[0xTryCatch](https://github.com/0xTryCatch)

[shirioko](https://github.com/shirioko)

