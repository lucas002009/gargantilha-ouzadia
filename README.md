# Gargantilha com nome · Ouzadia

Página de venda da gargantilha com nome personalizado. Enquanto o cliente digita o nome, o site gera ao vivo uma prévia 3D do pingente, com pavê de pedras e corrente de elos.

## Como ajustar

Abra `index.html` e edite o bloco `CONFIG` no começo do primeiro `<script>`:

- `whatsapp`: número com DDI e DDD, só dígitos (ex.: `5598999999999`). Vazio = o cliente escolhe o contato.
- `preco`: preço único para nomes de até 12 letras (R$ 799).
- `banho`: opções de banho (prata sem banho, ródio, ouro 18k), sem acréscimo.
- `pedra` e `corrente`: texto fixo que vai no pedido.
- `parcelas` e `prazo` (30 dias; falta definir se corridos ou úteis).

## Arquivos

- `index.html`: a página inteira (HTML, CSS e JS).
- `fonts/`: Pacifico (OFL), a fonte do nome no 3D. Satisfy (Apache 2.0) fica guardada, sem uso.

A prévia 3D usa [Three.js](https://threejs.org) e [opentype.js](https://opentype.js.org), carregados do jsDelivr.
