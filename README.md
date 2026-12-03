<div align="center">

<img src="docs/banner.png" alt="Memo: flashcards com repetição espaçada, 100% offline" width="100%">

<br><br>

![PWA](https://img.shields.io/badge/PWA-instalável-111113?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-puro-111113?style=flat-square&logo=javascript&logoColor=white)
![IndexedDB](https://img.shields.io/badge/IndexedDB-dados%20locais-111113?style=flat-square)
![Offline](https://img.shields.io/badge/offline-100%25-111113?style=flat-square)

Flashcards com repetição espaçada, pensados para o celular. Funciona sem internet e sem conta.

**[Abrir o app](https://isabelacostamach.github.io/Memo/)**

</div>

<br>

<p align="center">
  <img src="docs/hoje.png" width="200" alt="Tela Hoje">
  <img src="docs/baralho.png" width="200" alt="Lista de cartões de um baralho">
  <img src="docs/pergunta.png" width="200" alt="Frente do cartão">
  <img src="docs/resposta.png" width="200" alt="Verso do cartão, com os botões de resposta">
</p>

## O que ele faz

| Área | O que entrega |
| --- | --- |
| **Revisão** | Cartões que viram ao toque e quatro respostas (Errei, Difícil, Bom, Fácil), com a prévia de quando o cartão volta |
| **Repetição espaçada** | Cada cartão reaparece no momento certo, com intervalos que crescem a cada acerto |
| **Hoje** | Pendentes, atrasados e novos do dia, progresso diário e sequência de dias seguidos |
| **Baralhos** | Organizados por assunto, com explicação, imagem e favoritos |
| **Importar CSV** | Cria baralhos e cartões a partir de uma planilha |
| **Buscar** | Procura em perguntas, respostas e explicações |
| **Progresso** | Revisões por dia, taxa de acerto e evolução dos cartões |
| **Backup** | Exporta e restaura tudo em um arquivo JSON |

## Instalar no iPhone

1. Abra o [Memo](https://isabelacostamach.github.io/Memo/) no Safari.
2. Toque em **Compartilhar** e depois em **Adicionar à Tela de Início**.
3. Abra o app uma vez com internet. Depois disso, ele funciona offline.

## Importar por CSV

Colunas: `baralho; pergunta; resposta; explicação` (ou só `pergunta; resposta`). Vírgula, ponto e vírgula e tab funcionam.

```csv
baralho;pergunta;resposta;explicação
Geografia;Qual é a capital da Austrália?;Camberra.;Sydney é a maior cidade, mas não a capital.
```
