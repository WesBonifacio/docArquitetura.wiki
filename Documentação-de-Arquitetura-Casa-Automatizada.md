# Introdução
O projeto tratasse de uma automação residencial no qual busca facilitar atividades simples dentro de uma casa. Ações como ligar uma lâmpada, ligar um aparelho eletrônico entre outras possibilidades conforme o usuário definir.

Qualquer pessoa poderá utilizar para aumentar sua comodidade e permitir que pessoas com alguma deficiência que dificulte sua locomoção possam ter maior acessibilidade. O usuário irá ter a necessidade de ter internet e um smartphone em conjunto com o dispositivo de controle.

O Projeto irá contar com uma placa raspberry pi zero. Esta placa tem como proposito estabelecer a comunicação com a nuvem. Ou seja, o aplicativo irá enviar os dados para o servidor. As informações serão recebidas pela raspberry da nuvem e enviadas para o hardware que controla os mecanismos de automação.

Portanto uma instalação na parte elétrica e uma predefinição dos controles da casa precisaram ser definidos para a colocar o projeto em funcionamento. Após estas etapas a casa poderá ser controlada pelo celular a partir de qualquer ponto geográfico desde que tenha acesso a internet.

![](https://attachment.outlook.live.net/owa/weslley_CAP@hotmail.com/service.svc/s/GetAttachmentThumbnail?id=AQMkADAwATY0MDABLThmNmEtNjYAZGQALTAwAi0wMAoARgAAAwGMFvkpgwNLtkoRO18EO6sHAAtm6cnBpeRKgEGT0iJt3qcAAAIBRwAAAAtm6cnBpeRKgEGT0iJt3qcAAnTGTToAAAABEgAQAHxEGjBYqDtKu2mCrLUFGoU%3D&thumbnailType=2&X-OWA-CANARY=lmnarpCagEml5EqmvPMIYkBWmQOTGtYYwuPE4-1EtWL3HN-7Aky391WJEFDIMfWuNZC72PhFtds.&token=eyJhbGciOiJSUzI1NiIsImtpZCI6IjA2MDBGOUY2NzQ2MjA3MzdFNzM0MDRFMjg3QzQ1QTgxOENCN0NFQjgiLCJ4NXQiOiJCZ0Q1OW5SaUJ6Zm5OQVRpaDhSYWdZeTN6cmciLCJ0eXAiOiJKV1QifQ.eyJ2ZXIiOiJFeGNoYW5nZS5DYWxsYmFjay5WMSIsImFwcGN0eHNlbmRlciI6Ik93YURvd25sb2FkQDg0ZGY5ZTdmLWU5ZjYtNDBhZi1iNDM1LWFhYWFhYWFhYWFhYSIsImFwcGN0eCI6IntcIm1zZXhjaHByb3RcIjpcIm93YVwiLFwicHJpbWFyeXNpZFwiOlwiUy0xLTI4MjctNDA5NjAwLTI0MDYxMTUwMzdcIixcInB1aWRcIjpcIjE3NTkyMjEwMTA1NTY2MzdcIixcIm9pZFwiOlwiMDAwNjQwMDAtOGY2YS02NmRkLTAwMDAtMDAwMDAwMDAwMDAwXCIsXCJzY29wZVwiOlwiT3dhRG93bmxvYWRcIn0iLCJuYmYiOjE1MzY5NjQ3OTcsImV4cCI6MTUzNjk2NTM5NywiaXNzIjoiMDAwMDAwMDItMDAwMC0wZmYxLWNlMDAtMDAwMDAwMDAwMDAwQDg0ZGY5ZTdmLWU5ZjYtNDBhZi1iNDM1LWFhYWFhYWFhYWFhYSIsImF1ZCI6IjAwMDAwMDAyLTAwMDAtMGZmMS1jZTAwLTAwMDAwMDAwMDAwMC9hdHRhY2htZW50Lm91dGxvb2subGl2ZS5uZXRAODRkZjllN2YtZTlmNi00MGFmLWI0MzUtYWFhYWFhYWFhYWFhIn0.k3FHmY4xumY39wTOQPZD7EEIsuIeq47mRRdgm29aa_Y3QMQ69cOYHbRwShNf-8Hxn5TSxteuBYWxHauvwcWaZ5EQIlrryG7su7ZpvbR_H5ofO4r7b0P9sn43M0Vou_3ifB3LpKldqQa2oIPA3qedZSRVY0AEYEEESgYqyBq0UESESvLvzZHVQnjrmb3Yq8s1mAndU3i2DAA1ncR2TJuvz6gIdNfsuqwMasJi_a19gR09-e5jgnV7mYUFt0n2BhWJ4xG935chvYbn0FY4DPJjYatAMF70kCvlfG161OXjjXF_-HGfreE_SV5NJIhNvhqCYm8eWmOFSJ8HEMnD_wSvfg&owa=outlook.live.com&isc=1)

# Placa de Controle
A automação da maquete irá contar com componente que será a central de comandos de toda estrutura. Ou seja, uma placa que ira transmitir e receber informações da nuvem. Para isso a placa utilizada será a Raspberry Pi Zero. A descrição de seus atributos será usada as informadas pelo vendedor, como segue:

Especificações da Placa:

802.11 b/g/n wireless LAN Bluetooth 4.1 Bluetooth Low Energy (BLE) 1GHz, single-core CPU 512MB RAM Mini HDMI and USB On-The-Go ports Micro USB power HAT-compatible 40-pin header Composite video and reset headers CSI camera connector

Componentes extras:

Alguns componentes usados são resistores, leds e fios de cobre. Afim de simular o acionamento de automação na maquete. Os resistores usados foram em valores alternados entre 720 ohns a 1100 ohns. As características básicas dos leds são: auto brilho e cores que variam em verde, laranja e azul.

# Maquete
Para simbolizar uma automação real, foi usada uma maquete de uma casa. A maquete é composta por acessórios que representam as funcionalidades do aplicativo. Por exemplos os leds que iram representar as lâmpadas da casa. A descrição da maquete foi utilizada a do fornecedor como segue:

![](http://mlb-s2-p.mlstatic.com/18115-MLB20150988660_082014-O.jpg)
![](http://mlb-s2-p.mlstatic.com/18168-MLB20150987856_082014-O.jpg)

Maquete Casa Térrea escala 1:25 Maquete universitária para automação Maquete Escolar - Escala: 1:25 - Material: Madeira MDF 3mm - Dimensões: 48×40×17 (CxLxA cm) medidas em centímetros - Comprimento: 48cm - Largura: 40cm - Altura: 17cm
