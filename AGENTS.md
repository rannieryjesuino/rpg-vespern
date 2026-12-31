# Vespern: guia para agentes

Repositório de documentação e arte de um cenário de RPG de mesa: dark fantasy medieval com horror cósmico e psicológico. Não há código. O trabalho aqui é escrever worldbuilding, manter o cânone coerente e produzir arte no estilo oficial.

Escreva em português do Brasil, com acentuação correta.

## Onde está cada coisa

| Caminho | Conteúdo |
| :--- | :--- |
| `docs/00-visao-geral.md` | Pilares, referências criativas e **tabela de maturação**. Comece por aqui |
| `docs/01-quiesis/` | A Quiesis: conceito, visual, estágios, efeitos, ameaças |
| `docs/02-reinos-e-faccoes/` | Os Três Reinos (Coroa de Lormar, Império de Shenkai e Pacto de Kilmara), governos, heráldica, Guerra Fria, magia e cura |
| `docs/03-deuses-e-cosmologia/` | Panteão e a relação dos deuses com a Quiesis |
| `docs/04-mundo-geografia-povos/` | Reservado: geografia, história, povos |
| `assets/images/` | Referências visuais e artes aprovadas |
| `.agents/skills/` e `.claude/skills/` | Skills e pontos de entrada. A skill de Khasmas tem fonte única em `.agents/skills/`. |

## Cânone

Cada tema tem um grau de maturação: **Consolidado**, **Direção Definida**, **Em Discussão** ou **Pendente**. Ele aparece na tabela de `docs/00-visao-geral.md` e em alguns títulos de seção.

- Consolidado não muda sem o autor pedir. Se um pedido contradiz o cânone, aponte a contradição e pergunte qual lado vale.
- Não promova uma ideia a Consolidado por conta própria. Conteúdo novo entra como proposta, marcado assim.
- Não preencha uma lacuna em silêncio. Se precisar inventar um nome, deus, lugar ou regra para concluir a tarefa, diga o que inventou.
- Ao mudar o estado de um tema, atualize a tabela de maturação na mesma alteração.
- Cada fato mora em um doc só. Nos outros, coloque um link.

## Regras do cenário que mais se perdem

- **A Quiesis é calma, não destruição.** Lugar tomado por ela é limpo e intacto, e o horror é a falta de vontade de continuar. Não a trate como praga de zumbis, demônio ou nevasca.
- **Nenhum reino é o vilão.** Cada um tem um discurso público defensável e uma verdade escondida. Ao escrever pelo ponto de vista de um personagem, respeite o que ele teria como saber.
- **Cura mágica é divina, e nem todo deus cura.** A exceção é a cura quiescente do Império de Shenkai, que cobra um preço.
- **O sistema de regras não foi escolhido.** Escreva sem depender de mecânica específica.
- **Nomes e heráldica:** o nome do mundo (**Vespern**) ainda é provisório. Os nomes oficiais, governos e brasões dos Três Reinos estão consolidados — **Coroa de Lormar** *(Lormar, bandeiras azuis)*, **Império de Shenkai** *(Shenkai, bandeiras vinho)* e **Pacto de Kilmara** *(Kilmara, bandeiras amarelas/ocres)* —, com brasões oficiais em `assets/images/reinos/brasoes/`. No falar popular, o conjunto continua sendo chamado de "os Três Reinos"; em texto novo, use os nomes oficiais e evite "Time Azul/Vermelho/Amarelo".

## Arte

Para design, arte ou prompt de **Khasma nativo**, siga [Gerar Khasma](.agents/skills/gerar-khasma/SKILL.md). As instruções específicas de anatomia, olhos, textura e enquadramento prevalecem sobre o padrão geral. Para pessoa corrompida pela Quiesis, use o fluxo geral.

Para qualquer pedido de imagem, prompt ou avaliação de arte, siga `.claude/skills/gerar-arte/SKILL.md`. Se a sua ferramenta não carrega skills sozinha, abra o arquivo e siga o passo a passo.

Na skill, siga o bloco de estilo do gerador usado. Para pranchas de conceito 2D de personagem em GPT/Codex, siga a seção “Se você é o GPT (ChatGPT ou Codex)”.

Se você consegue gerar imagens, gere e mostre também o prompt. Se não consegue, entregue o prompt pronto para colar. Pergunte antes de usar API ou crédito pago.

## Arquivos e commits

- Pastas e arquivos em minúsculas, com hífen e sem acento.
- Commits em português, no padrão `docs: adicionar ...`, `art: ...` ou `chore: ...`, um assunto por commit.
- Não faça commit nem push sem o autor pedir. O repositório é público.
