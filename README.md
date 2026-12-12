# 🛡️ FactionForge

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-blue)
![Arquivo único](https://img.shields.io/badge/arquivo-%C3%BAnico-green)
![Dependências](https://img.shields.io/badge/depend%C3%AAncias-zero-brightgreen)
![Idioma](https://img.shields.io/badge/idioma-pt--BR-yellow)
![CI](https://github.com/allyxzs/factionforge/actions/workflows/ci.yml/badge.svg)

**Editor de facções e reputação para jogos**, direto no navegador: arquivo único, zero dependências, em pt-BR. É a peça de mundo vivo da família Forge — você define as **facções** (ícone, cor, alinhamento, sede e **patamares de reputação com desbloqueios**), as **relações entre elas** numa matriz simétrica com **grafo visual** e testa tudo num **simulador de jogador com propagação**: ajudar uma facção alegra as aliadas dela e irrita as inimigas, proporcionalmente à relação.

👉 **Use agora:** https://allyxzs.github.io/factionforge/

![Demonstração: abrindo as Facções de Aurel, ajudando a Guarda do Amanhecer com a reputação propagando para aliadas e inimigas, completando missão para os Filhos da Floresta, atacando a Legião da Caveira e avançando o dia com decaimento](assets/demo.gif)

## Capturas

![Lista de facções do conjunto com ícones 16×16, cor, alinhamento, sede, descrição e patamares de reputação](assets/print-faccoes.png)

![Grafo visual das relações entre as 6 facções e matriz simétrica editável de −100 a +100](assets/print-grafo.png)

![Simulador de jogador: reputação e patamar atual de cada facção, desbloqueios ativos e log de eventos com deltas e mudanças de patamar](assets/print-simulador.png)

## Como usar

1. **Comece pelo exemplo** — **Facções de Aurel** (genérico, para brincar sem medo): 6 facções (Guarda do Amanhecer, Círculo da Lua, Filhos da Floresta, Guilda das Moedas, Legião da Caveira e Engenheiros da Forja), com guerras, alianças e hostilidades já montadas. Ou crie um **novo conjunto**, guarde conjuntos na **biblioteca** e exporte/importe em JSON.
2. **Crie facções** ✏️ — nome, **ícone 16×16 desenhado por código** (12 ícones: escudo, espada, coroa, folha, engrenagem, lua, sol, caveira, moeda, torre, chama e onda), **cor**, alinhamento (ordeira/neutra/caótica), sede/local, descrição e **patamares de reputação editáveis** (nome + limiar + desbloqueio em texto, ex.: Honrado 500 → "loja rara liberada"). Editar, duplicar (a cópia herda as relações da original com terceiros) e excluir direto na lista.
3. **Monte as relações** 🔀 — matriz de **−100** (ódio total) a **+100** (aliança total), **simétrica**: editar A→B atualiza B→A na hora. O **grafo** mostra os nós em círculo com cor e ícone de cada facção, arestas coloridas por faixa de relação e espessura proporcional a |relação|.
4. **Confira as estatísticas** 📊 — facção mais aliada, mais isolada, pares em guerra e aliados, tensão média do mundo e validação do conjunto.
5. **Simule o jogador** 🎮 — reputação começa em **0** com todo mundo. Escolha a **facção-alvo**, clique numa **ação** (Ajudar +100, Comerciar +25, Doar +50, Completar missão +150, Atacar −100, Roubar −40 — todas configuráveis) e veja a **propagação** nas outras facções, o **patamar atual** de cada uma com os **desbloqueios ativos** e o **log de eventos**. **Avançar dia** aplica o decaimento; **resetar** volta tudo a 0.
6. **Exporte** ⬇ o JSON do conjunto para usar no seu jogo ou guardar de backup. Tudo fica salvo automaticamente no navegador.

## As regras do modelo, sem mistério

- **Faixas de relação:** **guerra** ≤ −60 · **hostil** −59 a −21 · **neutra** −20 a 20 · **amigável** 21 a 59 · **aliada** ≥ 60. No grafo: vermelho, laranja, cinza, verde-claro e verde, nessa ordem.
- **Matriz simétrica sempre:** a relação de A com B é a mesma de B com A (a diagonal é fixa). No **import JSON**, matriz **assimétrica é recusada** com aviso — corrija o arquivo para os dois lados baterem (par ausente conta como 0).
- **Patamares:** o jogador entra num patamar quando a reputação **atinge o limiar** dele (reputação = limiar já conta; limiar − 1 ainda é o patamar anterior). Limiares precisam estar em ordem **estritamente crescente** — fora de ordem, o salvar é **recusado** com aviso claro. Padrão: Odiado −1000, Hostil −500, Neutro 0, Amigável 250, Honrado 500, Exaltado 1000.
- **Clamp:** a reputação é limitada ao **intervalo dos patamares** da facção (do menor ao maior limiar; no padrão, −1000 a +1000). A propagação usa o **delta base** da ação mesmo se a facção-alvo já bateu no clamp.
- **Propagação:** ao aplicar uma ação de delta `D` na facção-alvo, cada outra facção muda **`D × fator × relação/100`**, com fator configurável (padrão **50%**). Ex.: ajudar A em **+100** com relação A–B **+50** dá **+25** em B; uma inimiga C com relação **−80** perde **40**. Deltas e reputações são arredondados a 2 casas decimais.
- **Decaimento:** **avançar dia** move a reputação de cada facção **X pontos em direção a 0** (padrão **10 pontos/dia**, configurável), sem ultrapassar o zero. Ex.: 500 → 490; −200 → −190; 5 → 0.
- **Desbloqueios ativos:** acumulam do **patamar base** (maior limiar ≤ 0, ex.: Neutro) até o patamar atual — quem é Honrado mantém o desconto de Amigável. Abaixo da base, vale só a penalidade do patamar atual (ex.: Hostil = "guardas hostis, preços +50%").
- **Estatísticas:** **mais aliada** = maior soma de relações; **mais isolada** = menor soma; **tensão média do mundo** = média de |relação| entre todos os pares (0 = mundo indiferente; 100 = todo mundo em extremos).

## Limites honestos

- **Modelo simples de propagação linear:** a influência entre facções é uma regra de três proporcional à relação — não há memória de eventos, reputação que "esfria" relações entre facções, nem efeitos de segunda ordem (a mudança em B não re-propaga para as aliadas de B). Feito para calibrar números ("ajudar a Guarda deve custar caro com a Legião"), não para simular política de verdade.
- **JSON próprio:** o export/import usa o formato do FactionForge (`{app: "factionforge", version, name, factions, relations, actions}`), validado na importação (outro app, não-JSON, relação para facção inexistente, limiares fora de ordem e matriz assimétrica são recusados com mensagem clara, sem trocar o conjunto atual). **Não é** formato de Godot, Unity ou de nenhuma engine — serve como fonte de dados para você adaptar no seu projeto.
- **localStorage:** conjunto, biblioteca e simulação vivem naquele navegador — limpar os dados do site apaga tudo. Exporte o que for importante.
- **Ícones por código:** os 12 ícones são desenhos 16×16 gerados no próprio arquivo (sem imagens externas) — pixel art simples, pensada para protótipo; arte final é com você.
- O exemplo "Facções de Aurel" é **genérico, não-cânone**: um conjunto inventado para demonstrar a ferramenta, não são as facções oficiais de nenhum jogo.

## Desenvolvimento

Arquivo único `index.html`, sem build e sem dependências — abra no navegador e pronto. A verificação headless (`verify.py`, Playwright) cobre preset com estatísticas exatas, CRUD de facção pela UI, limiares fora de ordem recusados, matriz simétrica ao editar, grafo (nós/arestas + pixels), propagação exata em cenário controlado (+100 → +25/−40), patamar exatamente no limiar, decaimento exato e sem ultrapassar o zero, fator 0%/100%, clamp, ações configuráveis, export/import com 5 rejeições, biblioteca, autosave e responsivo a 390px — **47/47 checks**.
