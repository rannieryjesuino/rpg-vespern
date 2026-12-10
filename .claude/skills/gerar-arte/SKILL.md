---
name: gerar-arte
description: Gera imagens no estilo oficial de Vespern (nanquim, hachura, dark fantasy dessaturado), com o prompt usado, e revisa o resultado. Onde não houver gerador de imagem, entrega o prompt pronto para colar e as referências para anexar. Use sempre que alguém pedir arte, ilustração, retrato, NPC, cena, local, criatura, capa, prancha ou prompt de imagem para o cenário, pedir para corrigir ou avaliar uma imagem gerada, ou quiser manter um personagem igual entre imagens, mesmo sem citar "estilo" ou "skill".
---

# Gerar arte de Vespern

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
   - [`references/modelos.md`](references/modelos.md): sempre. Formato e abertura para personagem, cena ou criatura.
   - [`references/reinos.md`](references/reinos.md): para conferir paleta e escolher os recortes de um reino.
   - [`references/quiesis.md`](references/quiesis.md): quando houver pessoa afetada ou criatura, ou dúvida sobre a Geada.
4. **Procure um personagem existente** em `assets/images/personagens/`. Se houver, use a identidade salva sem reescrevê-la.
5. **Monte o prompt** na ordem abaixo (GPT e Codex: com os ajustes de "Se você é o GPT") e confira a lista "Antes de gerar".
6. **Gere a imagem,** se puder. Veja "Gerar".
7. **Revise** com [`references/revisao.md`](references/revisao.md), seja a imagem sua ou trazida pela pessoa.
8. **Entregue** no formato abaixo.

### Lendo pela web

Os links desta página são relativos. Se você abriu a skill por URL, use estas bases:

- Referências da skill: `https://raw.githubusercontent.com/rannieryjesuino/rpg-vespern/main/.claude/skills/gerar-arte/`
- `docs/` e `assets/`: `https://raw.githubusercontent.com/rannieryjesuino/rpg-vespern/main/`

Se um arquivo necessário não abrir, diga qual e peça o conteúdo. Não adivinhe.

## Ordem do prompt

Uma linha em branco entre os blocos. O assunto vem primeiro porque é o que o gerador mais respeita.

1. **Abertura:** o modelo do tipo, preenchido.
2. **Luz:** uma frase (ver "Luz").
3. **Reino:** os blocos de lugar e roupa, **cortados** para o que aparece no quadro. Em retrato, fique só com a roupa da pessoa e um elemento de arquitetura; torre, navio ou soldado citado acaba desenhado.
4. **Quiesis:** o bloco de um estágio, se houver, começando por onde a Geada está ("Inside the courtyard only, ..."). Se o bloco do reino falar de chuva, poeira ou vento, limite isso à área não tocada.
5. **Estilo:** o bloco fixo, sem alterações.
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

## Blocos dos reinos

Monte com **um** bloco de lugar (exterior ou interior) mais o de roupa. Paletas e recortes: [`references/reinos.md`](references/reinos.md).

**Não escreva o nome do reino no prompt.** "Red kingdom" vira estandarte vermelho em casa europeia. O que identifica o reino é a arquitetura e o corte da roupa: pelo menos dois desses elementos precisam estar visíveis e descritos na abertura. O mesmo vale para casa pobre: ela tem menos coisa, não outra cultura.

### Azul

```text
Exterior: northern gothic kingdom: grey weathered stone, pointed arches, flying buttresses, tall narrow windows, square crenellated towers. Cold rain, low mist, overcast sky.
```

```text
Interior: ribbed stone vaults or heavy oak beams, narrow lancet windows with leaded glass, an iron candle chandelier, worn flagstones.
```

```text
Clothing is layered wool and worn plate armor in slate blue and iron grey, with thin tarnished-gold trim, leather straps and heavy cloaks.
```

### Vermelho

```text
Exterior: mountain empire inspired by imperial Chinese architecture: multi-tiered towers with dark upturned tile roofs, wooden columns in faded oxblood, bracketed eaves, massive grey stone walls, carved stone bridges. Rain in the cities, snow in the mountains.
```

```text
Interior inspired by imperial Chinese timber architecture: heavy dark timber frame with interlocking bracketed beams and faded oxblood posts, wooden lattice windows backed with paper, scroll shelves, glazed ceramic jars, brass instruments, worn plank floor.
```

```text
Clothing is inspired by imperial China: layered cross-collared robes in charcoal and dark wine red, one side folded over the other and tied with a cloth sash, with wide sleeves; commoners wear the same cut, shorter and patched; soldiers wear dark lamellar armor.
```

### Amarelo

```text
Exterior: desert trading confederation inspired by medieval Middle Eastern port cities: sun-worn sandstone walls, horseshoe and pointed arches, domes, slender towers, flat roofs, patched canvas awnings, lateen-sailed ships, pack camels. Dry dusty haze under a flat, sand-colored overcast sky.
```

```text
Interior inspired by medieval Middle Eastern houses: thick sandstone walls with arched niches, hanging patched canvas, woven rugs, stacked crates and sacks, dusty light through a pointed arch.
```

```text
Clothing is loose layered linen and wool in sand, brown and dull ochre, with headwraps, satchels and tool belts; mercenaries wear scuffed lamellar over cloth.
```

## Blocos da Geada

Um estágio por área. Se o pedido não disser, use o 2 em lugar habitado e o 3 em lugar abandonado, e avise. Pessoas afetadas, criaturas e regras de clima: [`references/quiesis.md`](references/quiesis.md).

A Geada fica rente à superfície. Não é floco de neve, raiz, coral nem raio, e não emite luz.

**Estágio 1: Frio Estranho**
```text
The first trace of a supernatural frost: a few hair-thin pale lilac lines along the corners and joints of the stonework, here and there splitting into a tiny straight branch, easy to miss. Colors near them look slightly faded.
```

**Estágio 2: Geada**
```text
A thin glassy film of supernatural frost lies flat on the nearest surfaces, spreading in short, fine, angular branches of pale greyish lilac that hug the surface. Breath hangs in the air as still vapor. Water is flat as glass. A few tiny round lilac specks hang motionless in the air.
```

**Estágio 3: Renda**
```text
Supernatural frost covers the surfaces as funerary lace: a flat, closed, symmetrical mesh of fine pale lilac filigree, like mourning embroidery laid over stone, wood and cloth. Dust, ash and tiny round silver-lilac specks hang perfectly motionless and evenly spaced in the air. The air is clear and windless. The place is clean, intact and eerily peaceful.
```

**Estágio 4: Vitrificação**
```text
The place is vitrifying: stone has turned to frosted cut glass, wood to cold white porcelain, all overlaid with a flat, symmetrical lace of pale lilac frost. Water is a solid, perfectly smooth pane. Round silver-lilac specks hang motionless. Cold diffuse light, no warmth anywhere near. Everything is intact, clean and silent.
```

**Estágio 5: Quietude**
```text
Absolute stillness: the whole place is a timeless tableau of milky porcelain, frosted glass and unbroken pale lilac funerary lace. Nothing moves and nothing is damaged. Even, shadow-soft light with no visible source. Motionless silver-lilac specks fill the air at regular intervals. Vast empty space, serene and deeply wrong.
```

## Luz

Use uma fonte dominante. O contraste entre o frio do mundo e um único ponto quente é a assinatura do cenário.

- **Padrão:** céu encoberto, luz fria e difusa, mais uma fonte quente pequena (lanterna, vela, brasa) perto do rosto ou das mãos.
- **Sem calor:** Quiesis nos estágios 4 e 5. A falta da luz quente é o que conta a história.
- **Amarelo:** luz de poeira, opaca, com sol encoberto. Nunca dourada de pôr do sol.

## Referências para anexar

De 1 a 3 imagens de `assets/images/`. Mais que isso dilui o estilo.

- **Personagem:** `estilo-artistico-padrao.jpg`, mais um recorte do reino.
- **Cena:** um ou dois recortes do reino, em `assets/images/referencias/`. A tabela está em `reinos.md`.
- **Criatura:** só `estilo-artistico-padrao.jpg`, pelo traço.

Evite anexar as pranchas `reino-*-referencia.jpg`: o gerador tende a copiar os quatro quadros e a faixa de título. Evite também anexar artes de *Darkest Dungeon*, que puxam os olhos cobertos de preto. O nome do jogo só entra no bloco do GPT, que já traz a ressalva dos olhos; o Gemini acerta o estilo sem ele.

## Se você é o GPT (ChatGPT ou Codex)

O GPT tende a entregar uma ilustração lisa: traço fino e igual, pouco contraste, filtro roxo ou sépia, rosto embelezado e objetos decorativos a mais. Por isso ele segue um caminho próprio.

1. **Carregue as referências como imagem.** No Codex, abra cada arquivo local com `view_image` antes de gerar. No ChatGPT, use os anexos.
2. **Comece o prompt pelo papel de cada uma:** `Image 1 is the style reference: copy its ink line weight, solid blacks, contrast and flat color. Image 2 shows the architecture and materials of the place. Do not copy people or composition from either.` Essa frase substitui o bloco fixo de referências. Se só houver uma imagem, cite só ela.
3. **Use o bloco de estilo abaixo** no lugar do bloco fixo, logo depois dessa frase e **antes** da cena.
4. **Feche a cena** com `Show only the objects described here.`
5. **Gere e faça sempre o passe de tinta,** usando a imagem gerada como entrada. É uma etapa normal do processo e não conta como a correção única de "Gerar".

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

**Passe de tinta**
```text
Image 1 is the picture to redraw. Image 2 is the style reference. Redraw image 1 as if the artist of image 2 had inked it. Keep the composition, characters, poses, expressions, objects and eyes of image 1. Change only the rendering: thicken and roughen the outer contours, turn soft shadows into flat shapes of pure black with crisp edges, replace smooth skin shading with coarse hatching, raise the contrast, and remove any overall color tint and grain.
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
- [ ] Dois elementos do reino estão descritos na abertura, e o nome do reino não aparece.
- [ ] Um estágio de Quiesis por área, com clima e fogo compatíveis com ele.
- [ ] Nenhum símbolo religioso real (cruz, crescente). O panteão é fictício.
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

Só quando a pessoa aprovar. Salve a imagem e, ao lado, um `.md` com o mesmo nome. Pastas: `assets/images/personagens/`, `cenas/` ou `criaturas/`. Nome em minúsculas, com hífen e sem acento.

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
