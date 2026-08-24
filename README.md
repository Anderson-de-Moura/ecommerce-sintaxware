# Sintaxwear Ecommerce

Página inicial de um e-commerce de tênis inspirada no layout criado no Figma.
O projeto é uma página estática desenvolvida com HTML e CSS, sem JavaScript por enquanto.

## Estrutura do projeto

```text
ecommerce-sintaxware/
├── index.html
├── css/
│   ├── base/
│   │   ├── base.css
│   │   └── reset.css
│   ├── componentes/
│   │   ├── footer.css
│   │   ├── header.css
│   │   ├── hero.css
│   │   ├── newsletter.css
│   │   ├── panel.css
│   │   ├── product-cards.css
│   │   └── procutct-grid.css
│   ├── layout/
│   │   └── layout.css
│   └── styles.css
├── favicon/
│   └── favicon.svg
├── icons/
│   ├── bag.svg
│   ├── search.svg
│   └── user.svg
├── images/
│   ├── banner/
│   │   └── banner.jpg
│   ├── logo/
│   │   └── logo.png
│   └── README.md
└── js/
```

## Organização dos arquivos

- `index.html`: estrutura semântica da página inicial, menu, hero, categorias, produtos e rodapé.
- `css/base/reset.css`: reset global inspirado no Modern CSS Reset de Andy Bell.
- `css/base/base.css`: estilos fundamentais compartilhados pela aplicação.
- `css/layout/layout.css`: arquivo reservado para regras gerais de layout.
- `css/componentes/`: estilos separados por componente visual.
- `css/styles.css`: variáveis, tema global, links, container principal e utilitários.
- `images/`: banner principal e logo importado do Figma.
- `icons/`: ícones SVG do menu de navegação.
- `favicon/`: favicon exibido na aba do navegador.
- `js/`: reservado para futuras interações; atualmente não há JavaScript ativo.

## Como executar

Por ser uma página estática, basta abrir o arquivo `index.html` no navegador.

Também é possível usar uma extensão como **Live Server** no VS Code para atualizar a página automaticamente durante o desenvolvimento.

## Tecnologias

- HTML5
- CSS3
- SVG
- Google Fonts: Space Grotesk e DM Mono

## Observação

O arquivo `procutct-grid.css` mantém o nome definido na estrutura inicial do projeto.