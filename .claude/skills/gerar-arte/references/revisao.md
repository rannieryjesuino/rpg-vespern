# Revisar e corrigir uma imagem

Abra a imagem e compare com `assets/images/estilo-artistico-padrao.jpg` antes de opinar. Diga primeiro se aprova, depois o que falhou, do mais grave ao menos grave.

> **Exceção para divindades e símbolos sagrados:** não compare com `estilo-artistico-padrao.jpg`. Use [`divindades.md`](divindades.md) e o checklist de [`direcao-arte-divindades.md`](../../../../docs/03-deuses-e-cosmologia/direcao-arte-divindades.md), comparando com `assets/images/deuses/solenne-padrao.png` e `assets/images/deuses/vaelor-padrao.png`.

## O que reprova

1. **Olhos:** cobertos de preto, sem estar nas exceções de `SKILL.md`.
2. **Traço:** contorno fino e uniforme, sombra em degradê, aparência de 3D, foto ou anime.
3. **Cor:** saturação alta, roxo neon, vermelho vivo, pôr do sol dourado.
4. **Geada:** coral, gavinha enrolada, raiz, pétalas caindo, brilho elétrico, ou forma que não bate com o estágio.
5. **Reino irreconhecível:** cubra mentalmente as cores. Se a arquitetura e a roupa servirem para qualquer fantasia europeia e o reino não for a Coroa de Lormar, reprova.
6. **Cânone:** elemento de outro reino, símbolo religioso real, criatura com garras ou em ataque.
7. **Composição:** sem foco, gente demais, nenhum espaço vazio.
8. **Defeitos:** mãos, armas fundidas, texto falso, moldura copiada da referência.

Um erro pequeno num detalhe de fundo não reprova. Mencione e deixe a pessoa decidir.

## Editar ou refazer

- **Editar** quando a composição está boa e há até dois problemas. Peça uma mudança por vez na mesma conversa.
- **Refazer** quando o traço ou a composição falhou, ou depois de duas edições sem resultado. Volte ao prompt original e corrija o trecho que causou o erro, em uma conversa nova.

Toda edição começa com a mudança e termina com:

```text
Keep everything else exactly the same: composition, characters, line work, hatching, paper texture and colors.
```

## Correções prontas

**Olhos no escuro**
```text
Redraw the eyes so they are clearly visible, with defined irises and whites. Keep the heavy brow, but move the black shadow above and around the eyes, not over them.
```

**Traço limpo ou digital demais**
```text
Make the ink work rougher: thicker, uneven black contours, solid black shadow shapes with crisp edges, and visible cross-hatching instead of smooth gradients.
```

**Passe de tinta:** a cena está boa, mas parece pintura digital, tem pouco contraste ou filtro de cor

Vale para qualquer gerador. Envie a imagem gerada primeiro e `estilo-artistico-padrao.jpg` depois.

```text
Image 1 is the picture to redraw. Image 2 is the style reference. Redraw image 1 as if the artist of image 2 had inked it. Keep the composition, characters, poses, expressions, objects and eyes of image 1. Change only the rendering: thicken and roughen the outer contours, turn soft shadows into flat shapes of pure black with crisp edges, replace smooth skin shading with coarse hatching, raise the contrast, and remove any overall color tint and grain.
```

Se ainda falhar, refaça em uma conversa nova com o "Bloco de estilo para GPT" de `SKILL.md`, antes da cena, seja qual for o gerador.

**Reino irreconhecível**
```text
Keep the characters, poses and light, but replace the architecture, furniture and clothing cut with these: [blocos de lugar e roupa do arquivo do reino]. Remove banners, heraldry and any European medieval detail that does not belong.
```

**Cor viva demais**
```text
Lower the saturation across the whole image to muted, greyed watercolor washes. Keep only one small accent of warm light.
```

**Geada em floco de neve ou brilhando** (estágio 2)
```text
Replace the snowflake shapes with a thin glassy film that spreads in short, fine, angular branches lying flat on the surface, in pale greyish lilac. The frost gives off no light.
```

**Geada com cara de galho ou coral** (estágio 3 em diante)
```text
Replace the branching frost with a flat, closed, symmetrical lace mesh of fine pale lilac filigree lying tight against the surface, like funerary embroidery.
```

**Partículas caindo ou em forma de pétala**
```text
Replace the falling flakes with tiny round silver-lilac specks, evenly spaced and hanging motionless, with no trails and no direction.
```

**Imagem cheia demais**
```text
Simplify the scene: remove the secondary figures and small props, and let mist and overcast sky fill that space. Keep the main subject as the only focus.
```

**Moldura ou texto indesejado**
```text
Remove the border and all lettering, and extend the painted scene to every edge of the image.
```

## Quando o erro se repete

Se a mesma falha aparecer em três artes diferentes, o problema está nos blocos desta skill. Proponha a mudança no bloco em vez de continuar corrigindo imagem por imagem.
