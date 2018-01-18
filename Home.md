# Yowsup

Yowsup funciona por meio de camadas, cada uma tendo uma função. Elas são armazenadas em uma pilha.
Quando vamos de baixo para cima estamos recebendo uma mensagem.
Quando vamos de cima para baixo estamos enviando uma mensagem.

## **YowLayer:**
    Essa é a camada base de todas as classes. Nela é implementada a base de envio e recepção. Dados vindo de cima são dados que serão enviados, e dados que vem de baixo são dados que serão recebidos.

`class PassthroughLayer(YowLayer):`
    `def send(self, data):`
        `self.toLower(data)`

    `def receive(self, data):`
        `self.toUpper(data)`


All credits to:

[tgalal](https://github.com/tgalal)

[CODeRUS](https://github.com/CODeRUS)

[mgp25](https://github.com/mgp25)

[https://github.com/SikiFn](SikiFn)

[0xTryCatch](https://github.com/0xTryCatch)

[shirioko](https://github.com/shirioko)

