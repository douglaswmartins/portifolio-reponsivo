# Entrega 2 - CSS3 e Design Responsivo

## Descrição

Este projeto é a segunda entrega da disciplina de Desenvolvimento Front-end, focada na aplicação de CSS3 avançado, design responsivo e sistemas de grid para criar um portfólio web profissional e totalmente responsivo.

## O que foi desenvolvido

### Estrutura HTML5

- **index.html** - Página única com múltiplas seções:
  - Navegação responsiva com dropdown
  - Seção Hero com call-to-action
  - Seção Sobre com grid de informações
  - Portfólio de projetos com cards
  - Formulário de contato funcional
  - Footer completo

### Sistema CSS Modular

Arquivos CSS organizados por responsabilidade:

- **variables.css** - Sistema de design tokens com:

  - Paleta de cores padronizada
  - Tipografia responsiva
  - Espaçamentos consistentes
  - Breakpoints para responsividade
  - Transições e animações

- **grid.css** - Sistema de grid customizado:

  - Grid flexível de 12 colunas
  - Classes responsivas para diferentes tamanhos de tela
  - Breakpoints: mobile, tablet (md) e desktop (lg)
  - Sistema de containers

- **components.css** - Componentes reutilizáveis:

  - Navegação com menu dropdown
  - Menu mobile hambúrguer
  - Botões com variantes (primary, secondary)
  - Cards de projetos
  - Badges e tags
  - Formulários estilizados

- **main.css** - Estilos específicos das seções:
  - Hero section
  - Seção sobre
  - Galeria de projetos
  - Área de contato
  - Footer

### Recursos Implementados

#### Design Responsivo

- Layout adaptável para mobile, tablet e desktop
- Breakpoints otimizados para diferentes dispositivos
- Menu hambúrguer funcional para dispositivos móveis
- Grid responsivo que se adapta ao tamanho da tela
- Tipografia fluida e escalável

#### Interatividade JavaScript

- Menu mobile com animação de abertura/fechamento
- Dropdown de navegação com controle de estado
- Fechamento automático de menus ao clicar fora
- Acessibilidade com atributos ARIA
- Navegação suave entre seções

#### Sistema de Grid Customizado

- Grid de 12 colunas totalmente responsivo
- Classes utilitárias para diferentes larguras
- Sistema de colunas que se adapta automaticamente
- Suporte para nested grids

#### Componentes Reutilizáveis

- Sistema de botões com estados hover e active
- Cards de projeto com imagem, título e descrição
- Badges para tags de tecnologia
- Formulário de contato estilizado
- Navegação modular e reutilizável

## Estrutura de Arquivos

```
entrega-2/
├── index.html
├── README.md
└── assets/
    ├── css/
    │   ├── variables.css
    │   ├── grid.css
    │   ├── components.css
    │   └── main.css
    └── images/
        ├── profile.png
        ├── project1.png
        └── project2.png
```

## Tecnologias Utilizadas

- HTML5 semântico
- CSS3 avançado
- Flexbox
- CSS Grid
- Media Queries
- CSS Variables (Custom Properties)
- JavaScript Vanilla para interatividade

## Validação

Todos os arquivos HTML e CSS foram desenvolvidos seguindo os padrões W3C e boas práticas de desenvolvimento web.
