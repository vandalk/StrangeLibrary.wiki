## Introdução
O objetivo desse projeto é aprender a usar o "Escoria"!

A maior parte do aprendizado é com base no manual do escoria disponível em inglês [aqui.](https://fr.flossmanuals.net/creating-point-and-click-games-with-escoria/what-is-point-and-click-games/)

Apesar de ser uma boa fonte de informações, e uma fonte oficial, achei o manual um pouco confuso e difícil de entender, ou pelo menos de traduzir pra prática. Assim vou tentar usar esse espaço pra documentar o que estiver aprendendo, o que tiver entendido, e o processo de planejamento pra esse projeto.

## Estrutura do Escoria
O Escoria funciona como um projeto padrão de jogo Point & Click no Godot, para você copiar, abrir e começar a customizar.

--- Explicar aqui a Estrutura de Pastas do Escoria ---

Um Jogo Point & Click, usando o Escoria, será composto de várias partes trabalhando juntas. Algumas partes são padrões do Escoria, e serão utilizadas por ele ao longo do jogo todo, como por exemplo: Inventário, Caixa de Diálogo, Menu de Ações, Menu de Início do Jogo, menu de Pause, menu se sair. 

Outras partes possuem requisitos específicos de configuração para funcionarem, mas serão muito customizadas pelos criadores do jogo, não só em seu conteúdo, como em sua quantidade, como por exemplo: itens de interação, o personagem do jogador, os lugares e cenários por onde o jogador vai andar e interagir.

Todas essas partes serão compostas do que o godot trata como uma "scene" (cena), o que pode gerar uma pequena confusão de nomenclatura, já que um item não passa de uma "scene" com uma configuração específica, e uma cena do jogo também é uma "scene" do godot, mas com outra configuração.

O escória usa alguns "tipos" de "scenes":
- Relacionados ao "Jogo" em si:
  - Item
    - Itens "pegáveis"
    - Itens "não-pegáveis"
    - Jogador (Sim, o jogador é um tipo especial de "Item")
  - Cenas Principais
- Relacionados à interface do jogador:
  - Inventário
  - Caixas de Diálogo ??
  - Menus ??
  - Itens de Inventário ??

## Na Prática
--- Planeje seu jogo ---

--- Divida ele em elementos do escoria: exemplos superficiais de divisão ---

O que mais explorar sobre o escória?
- Processo detalhado?
- Referencia:
  - Item
    - tipos de item
  - Inventory
  - Diálogos
  - Menus


