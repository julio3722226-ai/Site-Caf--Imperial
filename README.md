CAFÉ IMPERIAL — GUIA DAS IMAGENS
================================

PASTAS
  img/logo/              Logotipos (não mexer, a menos que a marca mude).
  img/produtos/          Fotos dos itens do cardápio (as mostradas em cardapio, pedido e admin).
  img/logos_principais/  Fotos de destaque das páginas inicio.html e index.html.
  img/banners/           Reservada para banners/faixas futuros (vazia por enquanto).

REGRAS PARA NOVAS FOTOS
  - Formato .jpg, .jpeg, .png ou .webp (preferência: .jpg).
  - Nomes em minúsculas, sem espaços, sem acentos e sem caracteres especiais.
    Use hífen para separar palavras. Exemplo: cafe-com-leite.jpg
  - Tamanho sugerido: 800 a 1200 px no lado maior e menos de 300 KB por foto.
  - Qualquer proporção funciona: o site corta sem esticar (object-fit: cover).
    Deixe o item principal (xícara, prato) próximo ao centro da foto.

ONDE COLOCAR E COM QUAL NOME (fotos do cardápio → img/produtos/)
  Café expresso ........ cafe-expresso.jpg
  Cappuccino ........... cappuccino.jpg
  Café com leite ....... cafe-com-leite.jpg
  Mocha ................ mocha.jpg
  Suco natural ......... suco-natural.jpg
  Chocolate quente ..... chocolate-quente.jpg
  Água mineral ......... agua-mineral.jpg
  Pão de queijo ........ pao-de-queijo.jpg
  Croissant ............ croissant.jpg
  Torrada .............. torrada.jpg
  Bolo de cenoura ...... bolo-cenoura-chocolate.jpg
  Brownie .............. brownie.jpg

  Para TROCAR uma foto, salve a nova com o MESMO nome na mesma pasta (substitui a antiga).
  Se um arquivo não existir, o cardápio mostra automaticamente um ícone no lugar (nada quebra).

PRODUTO NOVO
  1) Coloque a foto em img/produtos/ (ex.: img/produtos/tapioca.jpg).
  2) No painel admin → Cardápio, cadastre o produto e, em "Caminho da imagem",
     digite: img/produtos/tapioca.jpg

BANNERS (img/banners/)
  Ainda não há banners no site. Nomes sugeridos: banner-principal.jpg, banner-promocao.jpg
  (proporção larga, por exemplo 1600 x 600 px). Ao enviar, o caminho é ligado no HTML/CSS.

ATUALIZANDO DEPOIS
  Ao receber um novo ZIP de fotos, as imagens são copiadas para as pastas acima e
  os caminhos no HTML/CSS/JS são ajustados somente para arquivos que existirem.

OBSERVAÇÕES
  - Navegadores que já abriram o site guardam o cardápio no LocalStorage. Se uma foto
    nova não aparecer, abra o painel admin → Configurações e restaure os dados padrão
    (ou limpe os dados do site no navegador).
  - Arquivos antigos mantidos por compatibilidade: img/produtos/cafe.JPG, espresso.svg,
    croissant.svg, pao-de-queijo.svg, bolo-cenoura.jpg (este último ainda é usado em index.html).
