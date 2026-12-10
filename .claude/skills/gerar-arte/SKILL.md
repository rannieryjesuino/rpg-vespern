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
   - [`references/reinos.md`](references/reinos.md): quando houver lugar, pessoa ou objeto de um reino.
   - [`references/quiesis.md`](references/quiesis.md): quando houver Geada, pessoa afetada ou criatura.
4. **Procure um personagem existente** em `assets/images/personagens/`. Se houver, use a identidade salva sem reescrevê-la.
5. **Monte o prompt** na ordem abaixo e confira a lista "Antes de gerar".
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
3. **Reino:** o bloco do reino, **cortado** para o que aparece no quadro. Em retrato, fique só com a frase de roupa da pessoa e um elemento de arquitetura; torre, navio ou soldado citado acaba desenhado.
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

- **Zelador de Porcelana sozinho:** retire a frase sobre rostos e olhos.
- **Quiesis avançada ou final em pessoa:** troque `visible irises and whites` por `eyes open and visible but waxy`.
- **Máscara ou elmo fechado:** mantenha a frase e descreva os olhos visíveis pela abertura.
- **Prancha com título:** ver `modelos.md`.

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

Evite anexar as pranchas `reino-*-referencia.jpg`: o gerador tende a copiar os quatro quadros e a faixa de título. Evite também artes de *Darkest Dungeon* e o nome do jogo no prompt, porque os dois puxam os olhos cobertos de preto que este cenário não usa.

## Gerar

1. Carregue as referências escolhidas como imagem de entrada. Se só tiver o caminho e não conseguir ver a imagem, peça o anexo uma vez; sem ele, gere sem referência, retire o bloco fixo de referências e avise.
2. Envie ao gerador o prompt **inteiro e sem alterações**. Resumir ou reescrever os blocos fixos é a maior causa de estilo inconsistente.
3. Gere uma imagem por pedido, na proporção do modelo.
4. Revise. Se algo reprovar, corrija **uma** vez com a correção pronta de `revisao.md`. Se ainda falhar, mostre a melhor versão e diga o que ficou errado.

## Antes de gerar

- [ ] Existe um foco só, e dá para dizer qual é em cinco palavras.
- [ ] A ação é específica e a emoção é concreta.
- [ ] No máximo 3 figuras legíveis, com espaço vazio indicado.
- [ ] Um estágio de Quiesis por área, com clima e fogo compatíveis com ele.
- [ ] Nenhum símbolo religioso real (cruz, crescente). O panteão é fictício.
- [ ] Os blocos fixos estão inteiros, e nada na cena contradiz esses blocos.
- [ ] Não sobrou nenhum `[colchete]` sem preencher.

## Formato da entrega

**Imagem:** primeiro, quando você pôde gerar.

**Prompt:** sempre, em um único bloco de código, exatamente como foi enviado. Ele precisa funcionar em uma conversa nova.

**Referências:** os caminhos dos arquivos, na ordem. Se a pessoa for gerar por conta própria, são os que ela deve anexar.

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
