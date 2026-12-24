# Site da A80

Projeto piloto do site da A80: lojinhas de abajures, tonéis com fundo infinito, acessórios, estética e oficina, cadastro de carros e carros à venda.

O site é feito em HTML, CSS e JavaScript puros, sem instalação. Para ver no computador, abra o arquivo `index.html`.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | O site inteiro: textos, estilo e funcionamento |
| `logo.png` | Placa A 80 com fundo transparente |
| `placa-pedido.png` | Placa do botão Pedido |
| `hero.jpg` e `hero-celular.jpg` | Foto da abertura, no computador e no celular |
| `carro.webp` | Carro recortado, usado na arrancada da abertura |
| `sem-foto.jpg` | Imagem dos anúncios sem foto |
| `fotos/` | Fotos dos produtos e dos carros de exemplo |

## Onde trocar as informações

Tudo fica no `index.html`. Procure por:

- `const LOJA`: número de WhatsApp. O atual é inventado.
- `const LAMPS`: abajures, com nome, descrição, preço e foto.
- `const USOS`: tipos de tonel e preços.
- `const AC`: acessórios e busca na Amazon.
- `const OF`: produtos de estética e oficina.
- `const EXEMPLOS`: carros de exemplo.
- `const CARROS`: marcas e modelos do cadastro.
- `const OPC`: itens do carro.

## O que falta para o site definitivo

- **Banco de dados e login.** O cadastro de carros e a troca de fotos usam o armazenamento do Claude, que só existe na versão aberta no claude.ai. Fora dele, o anúncio fica salvo apenas no aparelho de quem cadastrou.
- Telefone, horários, preços e produtos reais.
- Fotos das peças da casa, no lugar das ilustrativas.
- Revisão das condições de intermediação por um advogado.

## Fotos

As fotos da pasta `fotos/` vêm do [Unsplash](https://unsplash.com/license), com uso comercial liberado, e foram recortadas. As placas dos carros foram borradas. A foto da abertura foi gerada por inteligência artificial.
