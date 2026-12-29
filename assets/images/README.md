# Imagens de Vespern

Para criar arte nova, use a skill [`gerar-arte`](../../.claude/skills/gerar-arte/SKILL.md).

## Referências oficiais

| Arquivo | Uso |
| :--- | :--- |
| `estilo-artistico-padrao.jpg` | Referência principal de traço, cor e tratamento de rosto |
| `reino-azul-referencia.jpg` | Prancha da **Coroa de Lormar** *(bandeiras azuis)* |
| `reino-vermelho-referencia.jpg` | Prancha do **Império de Shenkai** *(bandeiras vinho/vermelhas)* |
| `reino-amarelo-referencia.jpg` | Prancha do **Pacto de Kilmara** *(bandeiras amarelas/ocres)* |
| `referencias/` | Os 12 quadros das pranchas, recortados sem moldura nem título, para usar como entrada no gerador |

As pranchas valem para traço, arquitetura, roupa e paleta (os nomes de arquivo antigos `reino-*-referencia.jpg` e `referencias/{azul,vermelho,amarelo}-*.jpg` foram mantidos para não quebrar links). A forma da Geada segue [o documento da Quiesis](../../docs/01-quiesis/conceito-estetica-ameacas.md). Os símbolos religiosos que aparecem nas pranchas dos reinos não são cânone; os símbolos sagrados oficiais dos **7 deuses maiores** (SVG e PNG) ficam em `deuses/simbolos/`, e os **brasões oficiais dos Três Reinos** (SVG, PNG e pranchas históricas) ficam em `reinos/brasoes/`. As pranchas históricas das divindades — Lote 1 (#1 Solenne — opção A; #2 Vaelor — opção C), Lote 2 (#3 Mizuha — opção B; #6 Daliya — opção C) e Lote 3 (#4 Raizan — opção C; #5 Weiyang — opção G, *O Vaso a Meio*; #7 Naledi — opção B) — estão catalogadas em [`deuses/`](deuses/README.md).

## Artes aprovadas

Ficam em `personagens/`, `cenas/`, `criaturas/`, `deuses/` e `reinos/`. Para personagens, cenas e criaturas, cada imagem tem ao lado um `.md` de mesmo nome com o prompt usado.

## Referências por reino, divindade e criatura

- [Três Reinos (Coroa de Lormar, Império de Shenkai e Pacto de Kilmara)](reinos/README.md): brasões oficiais em `reinos/brasoes/` (SVG e PNG) e pranchas históricas de estudo (Lormar — opção 1B; Shenkai — opção 2A; Kilmara — opção 3A), seguindo [As Três Facções e a Guerra Fria](../../docs/02-reinos-e-faccoes/tres-faccoes-guerra-fria.md).
- [Divindades (Lote 1: Solenne e Vaelor; Lote 2: Mizuha e Daliya; Lote 3: Raizan, Weiyang, Naledi e Solenne — variante Nomalanga)](deuses/README.md): retratos-âncora, arquivos oficiais dos símbolos sagrados em `deuses/simbolos/` (SVG e PNG) e pranchas históricas dos 7 deuses maiores, seguindo a [Direção de Arte das Divindades](../../docs/03-deuses-e-cosmologia/direcao-arte-divindades.md).
- [Khasmas](referencias/khasmas/README.md): três variantes visuais canônicas das criaturas nativas da Quiesis.
