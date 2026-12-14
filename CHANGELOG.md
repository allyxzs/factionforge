# Changelog — FactionForge

Todas as mudanças relevantes deste projeto serão documentadas neste arquivo.
O formato segue, de forma simplificada, a ideia do Keep a Changelog e do
versionamento semântico. A versão atual é a indicada no README.

## [Não publicado]

### Acessibilidade

- Foco visível ao navegar por teclado (`:focus-visible`) em botões, campos,
  seletores, áreas de texto, links e elementos focáveis, com contorno na cor
  de destaque do tema. Antes, a folha de estilos não definia nenhum estilo
  de foco.

## [1.0.0]

### Adicionado

- Editor de facções e reputação para jogos em arquivo único
  (`index.html`), zero dependências, em pt-BR, direto no navegador.
- Exemplo inicial “Facções de Aurel”, genérico, com 6 facções.
- Cadastro de facções com ícone 16×16 desenhado por código (12 ícones),
  cor, alinhamento (ordeira/neutra/caótica), sede/local, descrição e
  patamares de reputação editáveis (nome, limiar e desbloqueio em texto);
  editar, duplicar e excluir na lista.
- Matriz de relações simétrica de −100 a +100 (editar A→B atualiza B→A) e
  grafo visual com nós em círculo e arestas coloridas por faixa de relação.
- Estatísticas: facção mais aliada, mais isolada, pares em guerra e
  aliados, tensão média do mundo e validação do conjunto.
- Simulador de jogador com reputação inicial 0, ações configuráveis,
  propagação proporcional às relações, patamar e desbloqueios ativos,
  log de eventos, avanço de dia com decaimento e reset.
- Biblioteca de conjuntos, export/import em JSON próprio validado e
  autosave no navegador (localStorage).
- Verificação headless com `verify.py` (47/47 checks no README).

### Limites conhecidos

- Propagação linear simples, sem memória de eventos nem efeitos de
  segunda ordem; serve para calibrar números, não simular política real.
- O JSON é formato próprio do FactionForge, não de Godot, Unity ou outra
  engine; conjunto, biblioteca e simulação vivem no localStorage daquele
  navegador.
- Ícones são pixel art simples gerada por código, pensada para protótipo.
