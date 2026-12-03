<div align="center">

<img src="docs/banner.png" alt="Memo: flashcards com repetição espaçada, 100% offline" width="100%">

<br><br>

![PWA](https://img.shields.io/badge/PWA-instalável-111113?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-puro-111113?style=flat-square&logo=javascript&logoColor=white)
![IndexedDB](https://img.shields.io/badge/IndexedDB-dados%20locais-111113?style=flat-square)
![Offline](https://img.shields.io/badge/offline-100%25-111113?style=flat-square)
![Dependências](https://img.shields.io/badge/dependências-0-98989f?style=flat-square)

**Revisão de flashcards com repetição espaçada, feita para o celular.**

<sub>Projeto pessoal, criado para estudar para certificações de dados e nuvem.</sub>

</div>

<br>

<p align="center">
  <img src="docs/hoje.png" width="200" alt="Tela Hoje, com cartões pendentes, atrasados e novos">
  <img src="docs/baralho.png" width="200" alt="Baralho DP-700 com a lista de cartões">
  <img src="docs/pergunta.png" width="200" alt="Frente do cartão, com a pergunta">
  <img src="docs/resposta.png" width="200" alt="Verso do cartão, com os botões Errei, Difícil, Bom e Fácil">
</p>

## Por que fiz o Memo

Eu estudo para certificações (DP-700, AWS CLF-C02 e outras) e queria revisar flashcards no iPhone sem depender de internet, de conta ou de assinatura. Nenhum app que testei juntava as três coisas: agendamento inteligente das revisões, importação fácil de CSV e um visual limpo. Então construí o meu.

O app inteiro cabe em **um único `index.html` (~29 KB)**, sem framework, sem build e sem dependências. Dá para abrir direto no navegador ou instalar na tela de início como um app de verdade.

## O que ele faz

| Área | O que entrega |
| --- | --- |
| **Revisão** | Cartões com animação de virar, 4 níveis de resposta (**Errei, Difícil, Bom, Fácil**) e prévia do próximo intervalo em cada botão |
| **Repetição espaçada** | Agendador inspirado no SM-2: fator de facilidade por cartão, intervalos que crescem a cada acerto e erros que voltam em 10 minutos |
| **Hoje** | Cartões pendentes, atrasados e novos (até 20 por dia), barra de progresso diário e sequência de dias seguidos |
| **Baralhos** | Organizados por assunto, com cartões de pergunta, resposta, explicação e imagem, além de favoritos |
| **Importar CSV** | Colunas `baralho; pergunta; resposta; explicação` (ou só `pergunta; resposta`). Detecta vírgula, ponto e vírgula ou tab, e cria os baralhos sozinho |
| **Buscar** | Procura em perguntas, respostas e explicações, com filtro de favoritos |
| **Progresso** | Revisões por dia nos últimos 14 dias, taxa de acerto em 30 dias, cartões novos, em aprendizado e maduros, e histórico recente |
| **Backup** | Exporta e restaura tudo (baralhos, cartões, imagens e histórico) em um arquivo JSON |

## Como a repetição espaçada funciona

Cada cartão guarda seu próprio intervalo e fator de facilidade. O botão escolhido define o que acontece:

| Resposta | Efeito |
| --- | --- |
| **Errei** | Volta em 10 minutos, zera a sequência de acertos e reduz o fator de facilidade |
| **Difícil** | Intervalo cresce pouco (×1,2) e o fator de facilidade cai |
| **Bom** | 1 dia, depois 3 dias, depois intervalo × fator de facilidade |
| **Fácil** | Salta mais longe (4 dias na primeira vez) e aumenta o fator de facilidade |

## Como funciona por baixo

```
index.html              app inteiro: HTML, CSS e JS
├─ IndexedDB            baralhos, cartões e histórico, tudo no aparelho
├─ sw.js                Service Worker: guarda o app em cache e abre sem internet
└─ manifest.webmanifest nome, ícones e modo standalone para instalar na tela de início
```

- **Offline de verdade:** o Service Worker guarda os arquivos no primeiro acesso e serve do cache nas próximas aberturas, atualizando em segundo plano. A tela de Progresso mostra quando o modo offline está pronto.
- **Dados só no aparelho:** nada vai para servidor. Por isso o backup em JSON existe, e vale exportar de vez em quando.
- **Feito para o iPhone:** respeita as áreas seguras (notch e barra inferior), usa fonte do sistema, barra de abas translúcida e respeita `prefers-reduced-motion`.
- **Importação robusta:** parser de CSV próprio, com suporte a aspas, quebras de linha dentro do campo, BOM e arquivos em `windows-1252` (comum em CSV exportado do Excel).

## Como usar

**No navegador**

```bash
git clone https://github.com/isabelacostamach/Memo.git
cd Memo
python3 -m http.server 8000
```

Abra `http://localhost:8000`. O Service Worker precisa de `localhost` ou HTTPS, então abrir o arquivo com duplo clique não ativa o modo offline.

**No iPhone**

1. Publique o repositório com HTTPS (por exemplo, ativando o GitHub Pages em *Settings → Pages*).
2. Abra o endereço no Safari.
3. Toque em **Compartilhar** e depois em **Adicionar à Tela de Início**.
4. Abra uma vez com internet para o modo offline ficar pronto.

## Formato do CSV

```csv
baralho;pergunta;resposta;explicação
AWS CLF-C02;O que é o modelo de responsabilidade compartilhada?;A AWS cuida da nuvem, o cliente cuida do que coloca nela.;Segurança "da" nuvem vs. segurança "na" nuvem.
Microsoft Fabric;O que é o OneLake?;O data lake único e unificado do Fabric.;Funciona como um "OneDrive para dados".
```

## Estrutura do repositório

```
.
├── index.html
├── sw.js
├── manifest.webmanifest
├── logo.png
├── icon-192.png
├── icon-512.png
├── apple-touch-icon.png
└── docs/
    ├── banner.png
    └── hoje.png, baralho.png, pergunta.png, resposta.png
```

## Sobre

Criado por **Isabela Costa Machado**, estagiária em dados e entusiasta de Engenharia de Dados.

<sub>O Memo é um projeto de portfólio e de uso pessoal.</sub>
