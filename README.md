# Gargantilha com nome · Ouzadia

Página de venda da gargantilha com nome personalizado. Enquanto o cliente digita o nome, o site gera ao vivo uma prévia 3D do pingente, com pavê de pedras e corrente de elos.

## Como ajustar

Abra `index.html` e edite o bloco `CONFIG` no começo do primeiro `<script>`:

- `whatsapp`: número com DDI e DDD, só dígitos (ex.: `5598999999999`). Vazio = o cliente escolhe o contato.
- `base`: preço por faixa de letras (1 a 5, 6 a 10).
- `banho` / `pedra`: acréscimo de cada opção.
- `parcelas` e `prazo`.

Os preços e o prazo que vêm no arquivo são **exemplos**.

## Arquivos

- `index.html`: a página inteira (HTML, CSS e JS).
- `fonts/`: Pacifico (OFL) e Satisfy (Apache 2.0), usadas no desenho 3D do nome.

A prévia 3D usa [Three.js](https://threejs.org) e [opentype.js](https://opentype.js.org), carregados do jsDelivr.
