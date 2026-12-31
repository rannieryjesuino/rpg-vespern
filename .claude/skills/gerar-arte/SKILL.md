---
name: gerar-arte
description: Gera imagens no estilo oficial de Vespern (nanquim, hachura, dark fantasy dessaturado), com o prompt usado, e revisa o resultado. Onde não houver gerador de imagem, entrega o prompt pronto para colar e as referências para anexar. Use sempre que alguém pedir arte, ilustração, retrato, NPC, cena, local, criatura, capa, prancha ou prompt de imagem para o cenário, pedir para corrigir ou avaliar uma imagem gerada, ou quiser manter um personagem igual entre imagens, mesmo sem citar "estilo" ou "skill".
---

# Gerar arte de Vespern

Para Khasmas nativos, use [Gerar Khasma](../../../.agents/skills/gerar-khasma/SKILL.md). Não aplique as regras gerais de olhos visíveis ou granulação a eles.

Para **divindades e símbolos sagrados**, siga obrigatoriamente [`references/divindades.md`](references/divindades.md) e [`docs/03-deuses-e-cosmologia/direcao-arte-divindades.md`](../../../docs/03-deuses-e-cosmologia/direcao-arte-divindades.md). Não use o bloco fixo de estilo mortal (aquarela em papel gasto) em retratos divinos; anexe os retratos-âncora aprovados de **Solenne** e **Vaelor** em `assets/images/deuses/` (onde também ficam as âncoras aprovadas do Lote 2 — **Mizuha** e **Daliya** — e do Lote 3 — **Raizan**, **Weiyang**, **Naledi** e **Nomalanga**, variante de **Solenne** no Pacto de Kilmara, completando os 7 deuses maiores).

O resultado desta skill é a **imagem gerada**, acompanhada do prompt que a criou.

- **Se você consegue gerar imagens** (ferramenta nativa, como no ChatGPT e no Gemini), gere. Não pare no prompt nem peça confirmação.
- **Se não consegue** (caso do Claude sem gerador conectado), entregue o prompt pronto para colar e diga isso em uma linha.
- **Se o único caminho cobra à parte** (API com chave, créditos), entregue o prompt e pergunte antes de gastar.
- **Se a pessoa pediu só o prompt,** não gere.

Converse em português. Escreva o prompt em inglês, que os geradores seguem com mais precisão; só textos que aparecem na imagem ficam em português.

## Passo a passo

1. **Entenda o pedido.** Só o assunto é obrigatório. Complete o resto a partir dos docs e diga o que escolheu. Pergunte apenas se não der para saber o que desenhar.
2. **Consulte o cânone.** Leia o doc do tema em `docs/`. Se a imagem exigir um detalhe que o cânone não define, escolha algo discreto e avise.
3. **Leia só as referências necessárias:**
   - [`references/modelos.md`](references/modelos.md): sempre para personagens mortais, cenas e criaturas.
   - [`references/divindades.md`](references/divindades.md): **obrigatório** quando houver divindade ou símbolo sagrado (junto com [`direcao-arte-divindades.md`](../../../docs/03-deuses-e-cosmologia/direcao-arte-divindades.md)).
   - `references/reinos/<reino>.md`: **obrigatório** quando houver lugar, pessoa ou objeto de um reino. Ver "Reinos".
   - [`references/quiesis.md`](references/quiesis.md): **obrigatório** quando houver Geada, pessoa afetada ou criatura.
4. **Procure um personagem existente** em `assets/images/personagens/`. Se houver, use a identidade salva sem reescrevê-la.
5. **Monte o prompt** na ordem abaixo (GPT e Codex: com os ajustes de "Se você é o GPT") e confira a lista "Antes de gerar".
6. **Gere a imagem,** se puder. Veja "Gerar".
7. **Revise** com [`references/revisao.md`](references/revisao.md), seja a imagem sua ou trazida pela pessoa.
8. **Entregue** no formato abaixo.

### Lendo pela web

Os links desta página são relativos. Se você abriu a skill por URL, use os endereços completos:

- https://raw.githubusercontent.com/rannieryjesuino/rpg-vespern/main/.claude/skills/gerar-arte/references/modelos.md
- https://raw.githubusercontent.com/rannieryjesuino/rpg-vespern/main/.claude/skills/gerar-arte/references/divindades.md
- https://raw.githubusercontent.com/rannieryjesuino/rpg-vespern/main/.claude/skills/gerar-arte/references/reinos/azul.md
- https://raw.githubusercontent.com/rannieryjesuino/rpg-vespern/main/.claude/skills/gerar-arte/references/reinos/vermelho.md
- https://raw.githubusercontent.com/rannieryjesuino/rpg-vespern/main/.claude/skills/gerar-arte/references/reinos/amarelo.md
- https://raw.githubusercontent.com/rannieryjesuino/rpg-vespern/main/.claude/skills/gerar-arte/references/quiesis.md
- https://raw.githubusercontent.com/rannieryjesuino/rpg-vespern/main/.claude/skills/gerar-arte/references/revisao.md
- `docs/` e `assets/`: partem de `https://raw.githubusercontent.com/rannieryjesuino/rpg-vespern/main/`

Se um arquivo obrigatório não abrir, **pare**, diga qual e peça o conteúdo. Não gere a imagem adivinhando.

## Ordem do prompt

Uma linha em branco entre os blocos. O assunto vem primeiro porque é o que o gerador mais respeita.

1. **Abertura:** o modelo do tipo, preenchido.
2. **Luz:** uma frase (ver "Luz").
3. **Reino:** os blocos de lugar e roupa do arquivo do reino, **cortados** para o que aparece no quadro. Em retrato, fique só com a roupa da pessoa e um elemento de arquitetura; torre, navio ou soldado citado acaba desenhado.
4. **Quiesis:** o bloco de um estágio, de `quiesis.md`, se houver, começando por onde a Geada está ("Inside the courtyard only, ..."). Se o bloco do reino falar de chuva, poeira ou vento, limite isso à área não tocada.
5. **Estilo:** escolha pelo gerador. Gemini e demais geradores fora do GPT usam o **Bloco fixo: estilo** (`grainy paper`). O gerador do GPT, no ChatGPT ou Codex, usa o **Bloco de estilo para GPT** (tons acinzentados, `no film grain`). Use apenas o bloco correspondente, sem alterações.
6. **Referências:** o bloco fixo, se houver anexo.
7. **Restrições:** o bloco fixo, mais a proporção.

Descreva o que deve aparecer. Uma negação no meio da cena ("no people") costuma trazer justamente aquilo; prefira "an empty street".

### Bloco fixo: estilo

```text
Style: 2D hand-inked gothic comic illustration. Thick, uneven black brush-pen contours, heaviest around the main figure's silhouette and thinner inside the forms. Shadows are solid black shapes with crisp edges, broken by visible hatching and cross-hatching where they meet the light. Color is laid in flat, muted watercolor washes on worn, grainy paper, with slight pigment mottling. The background is drawn with thinner lines and lower contrast than the subject. Faces are angular, distinctive and expressive, true to each person's age, with strong brows and dramatic shading; the eyes are always drawn clearly, with visible irises and whites, never lost in black shadow. Low saturation overall, somber medieval dark fantasy mood.
```

### Bloco fixo: referências

```text
Use the attached images only as a guide for line work, hatching, paper texture and color treatment. Create a new composition with new characters; do not copy their layout, people or frost shapes.
```

Com personagem recorrente, use no lugar dele o texto de "Manter o mesmo personagem", em `modelos.md`, seguido de: `Use the other attached images only as a guide for line work, texture and color treatment.`

### Bloco fixo: restrições

```text
Single full-bleed image, no border, no text, no lettering, no logo, no watermark. Not photorealistic, not a 3D render, not anime, no airbrushed gradients, no neon colors. Aspect ratio [X:Y].
```

### Exceções aos blocos fixos

Estes são os únicos casos em que o bloco de estilo ou de restrições muda:

- **GPT e Codex:** usam o bloco de estilo e a frase de referências próprios.
- **Zelador de Porcelana sozinho:** retire a frase sobre rostos e olhos.
- **Quiesis avançada ou final em pessoa:** troque o trecho de íris e branco dos olhos por `eyes open and visible but waxy`.
- **Máscara ou elmo fechado:** mantenha a frase e descreva os olhos visíveis pela abertura.
- **Prancha com título:** ver `modelos.md`.

## Reinos

Cada reino tem um arquivo com lugar, pessoas, objetos, paleta e recortes. **Abra o do reino pedido antes de escrever o prompt.** Sem ele, a cena vira Europa medieval genérica com um pano da cor do reino.

| Reino | Arquivo | Em uma linha |
| :--- | :--- | :--- |
| **Coroa de Lormar** *(bandeiras azuis)* | [`references/reinos/azul.md`](references/reinos/azul.md) | Gótico do norte europeu |
| **Império de Shenkai** *(bandeiras vinho)* | [`references/reinos/vermelho.md`](references/reinos/vermelho.md) | China imperial |
| **Pacto de Kilmara** *(bandeiras amarelas/ocres)* | [`references/reinos/amarelo.md`](references/reinos/amarelo.md) | Oriente Médio medieval e sul da África |

- **Não escreva o nome nem a cor do reino no prompt.** "Red kingdom" vira estandarte vermelho, e o gerador não conhece os nomes próprios do cenário.
- **Mostre pelo menos dois elementos do reino,** um de arquitetura e um de roupa, já na abertura. Casa pobre tem menos coisa, não outra cultura.
- **Pessoas variadas.** A influência define arquitetura e roupa. Os povos ainda não são cânone: descreva os traços da pessoa pedida, sem caricatura.
- **Cores:** no prompt, use nomes. Os códigos servem para conferir o resultado.
- **Sem reino definido** (Zona Neutra, estradas): pedra, madeira e lã em cinzas e marrons. Em grupo misto, cada pessoa carrega a cor do seu reino em **uma** peça.
- **Símbolos e brasões:** os **brasões oficiais dos Três Reinos** estão consolidados em `assets/images/reinos/brasoes/` (SVG e PNG) — **Coroa de Lormar** (*Espada e Chave*, `brasao-lormar.svg`), **Império de Shenkai** (*Os Três Picos e o Anel Armilar*, `brasao-shenkai.svg`) e **Pacto de Kilmara** (*Estrela de Rota sobre Chevron de Pedra*, `brasao-kilmara.svg`) — ver [`assets/images/reinos/README.md`](../../../assets/images/reinos/README.md). Quando a cena mostrar estandarte, selo ou escudo com heráldica de um reino, parta sempre do arquivo oficial (ou deixe o estandarte liso/gasto demais para ler se não for foco); não invente brasões novos. Os **7 deuses maiores** têm símbolos sagrados oficiais em `assets/images/deuses/simbolos/` (SVG e PNG) — **#1 Solenne** (opção **A** — *A Chama nas Mãos*), **#2 Vaelor** (opção **C** — *O Elo Quadrado*), **#3 Mizuha** (opção **B** — *Broto na Onda*), **#4 Raizan** (opção **C** — *A Cicatriz*), **#5 Weiyang** (opção **G** — *O Vaso a Meio*, prancha `simbolos-weiyang-opcoes-2.png`), **#6 Daliya** (opção **C** — *A Taça e a Flor*) e **#7 Naledi** (opção **B** — *O Portal da Lua Cheia*) — ver [`references/divindades.md`](references/divindades.md). Use sempre o arquivo oficial em `assets/images/deuses/simbolos/` como referência; **não redesenhe o símbolo a partir de prompt de imagem**. O símbolo sagrado vem do domínio do deus, não da cultura do Reino onde ele é padrão. Os símbolos presentes nas pranchas antigas dos reinos não são cânone.

## Luz

Use uma fonte dominante. O contraste entre o frio do mundo e um único ponto quente é a assinatura do cenário.

- **Padrão:** céu encoberto, luz fria e difusa, mais uma fonte quente pequena (lanterna, vela, brasa) perto do rosto ou das mãos.
- **Sem calor:** Quiesis nos estágios 4 e 5. A falta da luz quente é o que conta a história.
- **Pacto de Kilmara (amarelo/ocre):** luz de poeira, opaca, com sol encoberto. Nunca dourada de pôr do sol.

## Referências para anexar

De 1 a 3 imagens de `assets/images/`. Mais que isso dilui o estilo.

- **Personagem:** `estilo-artistico-padrao.jpg`, mais um recorte do reino.
- **Divindade ou símbolo sagrado:** `deuses/solenne-padrao.png` e `deuses/vaelor-padrao.png` (âncoras de estilo e consistência), mais o arquivo oficial do símbolo em `deuses/simbolos/` (`simbolo-<nome>.svg`/`.png`) como referência, sem redesenhar por prompt (as âncoras aprovadas de todos os 7 deuses maiores e **Nomalanga**, variante de Solenne no Pacto de Kilmara, também ficam em `assets/images/deuses/`). **Não** anexe `estilo-artistico-padrao.jpg`.
- **Cena:** um ou dois recortes do reino, em `assets/images/referencias/`. A tabela está no arquivo de cada reino. Se a cena destacar heráldica de um reino (estandarte, selo ou escudo), anexe também o brasão oficial em `assets/images/reinos/brasoes/` (`brasao-lormar.png`, `brasao-shenkai.png` ou `brasao-kilmara.png`).
- **Criatura:** só `estilo-artistico-padrao.jpg`, pelo traço.

Evite anexar as pranchas `reino-*-referencia.jpg`: o gerador tende a copiar os quatro quadros e a faixa de título. Evite também anexar artes de *Darkest Dungeon*, que puxam os olhos cobertos de preto. O nome do jogo só entra no bloco do GPT, que já traz a ressalva dos olhos; o Gemini acerta o estilo sem ele.

## Se você é o GPT (ChatGPT ou Codex)

O GPT tende a entregar uma ilustração lisa: traço fino e igual, pouco contraste, filtro roxo ou sépia, rosto embelezado e objetos decorativos a mais. Por isso ele segue um caminho próprio.

Para **prancha de conceito 2D de personagem** em GPT/Codex, use o **Bloco de estilo para GPT** e descreva na cena um fundo de papel cinza neutro, sem banho de cor quente.

1. **Carregue as referências como imagem.** No Codex, abra cada arquivo local com `view_image` antes de gerar. No ChatGPT, use os anexos.
2. **Comece o prompt pelo papel de cada uma:** `Image 1 is the style reference: copy its ink line weight, solid blacks, contrast and flat color. Image 2 shows the architecture and materials of the place. Do not copy people or composition from either.` Essa frase substitui o bloco fixo de referências. Se só houver uma imagem, cite só ela.
3. **Use o bloco de estilo abaixo** no lugar do bloco fixo, logo depois dessa frase e **antes** da cena.
4. **Feche a cena** com `Show only the objects described here.`
5. **Entregue a primeira imagem se o estilo estiver certo.** O "Passe de tinta" de `revisao.md` é só para quando o traço falhar.

**Bloco de estilo para GPT**
```text
Style: a page of dark gothic comic art, inked by hand with a loaded brush and black India ink, in the visual tradition of the game Darkest Dungeon. Ink carries the image; color only fills it.
Line: very thick, uneven black contours around every figure, much heavier than the lines inside it. Angular strokes that taper and chip.
Shadow: large flat shapes of pure black take over the shadow side of faces, the folds of clothing, the furniture and the corners of the room. Each surface has one flat color, one black shape and a band of coarse hatching between them, with no soft shading.
Contrast: strong. Lit areas are clearly pale and stand out against black.
Color: a few flat, greyed tones with neutral blacks and greys. No overall purple, brown or sepia tint, no film grain.
Faces: blocky, asymmetrical, plain and worn, true to their age, carved with angular black wedges under the brow, cheekbone and jaw. Unlike the game, the eyes are clearly visible, with irises and whites, never covered by shadow.
Hair and cloth: a few heavy, black-outlined clumps and folds, not fine strands or delicate ornament.
```

## Gerar

1. Carregue as referências escolhidas como imagem de entrada. Se só tiver o caminho e não conseguir ver a imagem, peça o anexo uma vez; sem ele, gere sem referência, retire o bloco fixo de referências e avise.
2. Envie ao gerador o prompt **inteiro e sem alterações**. Resumir ou reescrever os blocos fixos é a maior causa de estilo inconsistente.
3. Gere uma imagem por pedido, na proporção do modelo.
4. Revise. Se algo reprovar, corrija **uma** vez com a correção pronta de `revisao.md`. Se ainda falhar, mostre a melhor versão e diga o que ficou errado.

## Antes de gerar

- [ ] Existe um foco só, e dá para dizer qual é em cinco palavras.
- [ ] A ação é específica e a emoção é concreta.
- [ ] No máximo 3 figuras legíveis, com espaço vazio indicado.
- [ ] Você abriu o arquivo do reino e, se houver Geada, o `quiesis.md`.
- [ ] Dois elementos do reino estão descritos na abertura, e o nome do reino não aparece.
- [ ] Um estágio de Quiesis por área, com clima e fogo compatíveis com ele.
- [ ] Nenhum símbolo religioso real (cruz, crescente). O panteão é fictício: use os símbolos oficiais em `assets/images/deuses/simbolos/` (#1 Solenne — A; #2 Vaelor — C; #3 Mizuha — B; #4 Raizan — C; #5 Weiyang — G, *O Vaso a Meio*; #6 Daliya — C; #7 Naledi — B), sem redesenhá-los por prompt.
- [ ] Se for divindade, abriu `references/divindades.md` e cumpriu os 5 gatilhos obrigatórios, fundo cinza-carvão fosco e zero roupagem grega.
- [ ] Os blocos fixos estão inteiros, e nada na cena contradiz esses blocos.
- [ ] Não sobrou nenhum `[colchete]` sem preencher.

## Formato da entrega

**Imagem:** primeiro, quando você pôde gerar.

**Prompt:** sempre, em um único bloco de código, exatamente como foi enviado. Ele precisa funcionar em uma conversa nova.

**Referências:** os caminhos dos arquivos, na ordem. Se a pessoa for gerar por conta própria, são os que ela deve anexar.

**Lidos:** os arquivos da skill que você abriu de fato.

**Escolhas:** de uma a três linhas com o que você decidiu pela pessoa e o que ainda não é cânone.

Entregue uma imagem e um prompt. Faça variações só se pedirem, e nesse caso mude composição ou momento, nunca o estilo.

## Salvar uma arte aprovada

Só quando a pessoa aprovar. Salve a imagem e, ao lado, um `.md` com o mesmo nome. Pastas: `assets/images/personagens/`, `cenas/`, `criaturas/` ou `deuses/`. Nome em minúsculas, com hífen e sem acento.

```markdown
# <Nome>

- **Tipo:** personagem | cena | criatura
- **Doc relacionado:** <caminho em docs/, ou "nenhum">
- **Referências anexadas:** <caminhos>
- **Não canônico:** <detalhes inventados, ou "nada">

## Identidade
<só para personagens: o texto fixo, em inglês>

## Prompt
<o prompt final que gerou a imagem>
```
