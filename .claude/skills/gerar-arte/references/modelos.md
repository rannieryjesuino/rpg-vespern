# Modelos por tipo de arte

Cada modelo traz formato, regras de enquadramento e a abertura do prompt. Depois da abertura entram luz, reino, Quiesis, estilo e restrições, na ordem definida em `SKILL.md`.

## Personagens e NPCs

| Uso | Proporção | Enquadramento |
| :--- | :--- | :--- |
| Retrato | 4:5 | Peito para cima, rosto no terço superior |
| Corpo inteiro | 2:3 | Cabeça aos pés, com folga acima e abaixo |
| Folha de personagem | 3:2 | Frente, três quartos e costas, fundo de papel liso |

- Comece pelo que a pessoa carrega ou faz com as mãos. Uma ação pequena e específica conta mais que uma pose heroica.
- Dê uma emoção concreta ("relieved and ashamed of it"), não um adjetivo de clima ("dark", "mysterious").
- Roupa gasta no lugar certo para o ofício: joelho de quem reza, punho de quem escreve.
- Varie idade, corpo e feições. Sem instrução, o gerador repete o homem de 40 anos, cabelo preto e barba rala das referências.

```text
[Portrait / Full-body illustration] of [name or role], [age], [build], [face: shape, one memorable feature, hair]. They wear [clothing and wear marks]. They are [specific small action with an object]. Their expression is [concrete emotion]. [Framing]. Behind them, [one simple background element] fades into [mist / overcast sky / plain wall], drawn with thinner lines and low contrast.
```

### Manter o mesmo personagem

O que mantém alguém igual é repetir o mesmo texto e anexar a mesma imagem.

1. Na primeira arte aprovada, escreva a **identidade**: de 3 a 5 traços físicos fixos e um objeto de assinatura, em inglês. Roupa só entra se for marca registrada.
2. Salve em `assets/images/personagens/<slug>.md`, no formato descrito em `SKILL.md`.
3. Nas próximas, cole a identidade sem reescrever nada, anexe a arte aprovada como **primeira** referência e acrescente:

```text
The first attached image shows this exact character. Keep the same face, age, hair, build and signature object. Change only the pose, clothing condition and setting as described.
```

Para personagens recorrentes, gere antes a folha de personagem. Ela é uma referência melhor que um retrato.

## Cenas e locais

| Uso | Proporção | Enquadramento |
| :--- | :--- | :--- |
| Cena ou paisagem | 16:9 | Um foco, horizonte fora do centro |
| Interior | 4:3 | Um ponto de luz, sombra fechando as bordas |
| Capa ou pôster | 2:3 | Assunto embaixo, céu ou arquitetura ocupando o alto |
| Prancha de reino | 4:3 | Quatro quadros, ver abaixo |

- Monte em três planos: elemento escuro na frente, assunto no meio, arquitetura apagada na névoa ao fundo.
- No máximo 3 figuras legíveis. Multidão vira massa de silhuetas ou fica fora de quadro.
- Reserve de um terço a metade da imagem para céu, névoa, água ou parede.
- Escolha o instante antes ou depois do acontecimento. O clima do cenário é de tensão contida.

```text
Wide illustration of [place], [time of day and weather]. [Subject: who is doing what, where in the frame]. In the foreground, [one dark framing element]. In the distance, [architecture or landscape] dissolves into [mist / haze / snow]. [Which area stays empty] is left as open negative space.
```

### Prancha de quatro quadros

Gere cada quadro separado e monte depois. Assim cada cena sai mais nítida e dá para refazer só a que falhou. Se a pessoa quiser a prancha em uma imagem só, use:

```text
A comic page with four equal panels in a two-by-two grid on worn cream paper, each with a rough hand-inked black border and even gutters. A parchment ribbon banner at the top center reads exactly "[TÍTULO]" in bold hand-lettered capitals. Panel 1 (top left): [...]. Panel 2 (top right): [...]. Panel 3 (bottom left): [...]. Panel 4 (bottom right): [...].
```

Nesse caso, troque a primeira frase das restrições por `No text other than the banner title.` e retire a proibição de bordas. Confira a acentuação do título na imagem.

## Criaturas da Quiesis

| Uso | Proporção | Enquadramento |
| :--- | :--- | :--- |
| Prancha de bestiário | 3:4 | Corpo inteiro, fundo de papel quase vazio |
| Encontro em cena | 16:9 | Criatura pequena ou ao fundo, humano como escala |

- Use a descrição de `quiesis.md` e um estágio de 3 a 5.
- A criatura já está ali, parada, quando alguém a percebe. Não a desenhe atacando.
- Mostre um humano ou objeto comum para dar a escala.
- Na prancha de bestiário, não use o bloco de estágio nem descreva um cômodo: ele briga com o fundo vazio. Ponha só um pedaço de chão com renda sob a criatura.
- Não esconda o desenho no escuro: a luz é fria e uniforme, e a silhueta precisa ser lida de relance.

```text
Bestiary plate of a single creature, full body, centered on bare worn paper. [Creature block.] It stands on a small patch of floor covered in flat, pale lilac frost lace. Beside it, [one everyday object] gives the scale. Cold, even light reveals its whole silhouette.
```

```text
Wide illustration of [ordinary place], clean and intact. [Creature block.] It is [still posture], [where in the frame], unnoticed by or facing [human figure], who gives the scale. Cold, even light reveals its whole silhouette against [pale mist / empty wall].
```
