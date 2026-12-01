# Árvore Genealógica — Davi Felipe

Entrega 06 da Etapa 1 de **Mundo do Trabalho** (SENAI).
Faz parte do meu [portfólio](https://github.com/davifsousa2009-droid/portfolio).

🔗 **Página publicada:** https://davifsousa2009-droid.github.io/arvore-genealogica/

Minha família em três gerações, com a profissão de cada pessoa, no clima de um jogo de
plataforma dos anos 80: céu azul com nuvens em pixel, chão de grama e terra, moedas e uma
cor para cada geração. A minha carta é a dourada.

| Geração | Quem | Profissão |
|---------|------|-----------|
| 1 · Avós | Vó Cira (avó materna) | Artista visual |
| 1 · Avós | Vô Jorge (avô materno) | Chefe de segurança · BMG |
| 1 · Avós | Vô Diogo (avô paterno) | Trabalhava nas fábricas |
| 1 · Avós | Vó Francisca (avó paterna) | Trabalhava para o estado |
| 2 · Pais | Mãe Cibelle | Policial civil |
| 2 · Pais | Pai Bruno | Caminhoneiro |
| 3 · Filhos | Gabriel Felipe (irmão) | Técnico em mecatrônica |
| 3 · Filhos | Davi Felipe (eu) | Estudante de Técnico em Informática |

## Imagem da árvore

![Captura da página da árvore genealógica do Davi Felipe em três gerações: Vó Cira (artista visual) e Vô Jorge (chefe de segurança) são os pais da Mãe Cibelle (policial civil); Vô Diogo (trabalhava nas fábricas) e Vó Francisca (trabalhava para o estado) são os pais do Pai Bruno (caminhoneiro); Cibelle e Bruno são os pais de Gabriel Felipe (técnico em mecatrônica) e Davi Felipe (estudante).](arvore.png)

[arvore.png](arvore.png): captura da página publicada, em 1920 × 1080 px.

## Pesquisa

[pesquisa.md](pesquisa.md): como as profissões da minha família mudaram nos últimos 20 anos
e o que a inteligência artificial deve mudar nelas nos próximos 10, com fontes checadas.

## Processo

[PROCESSO.md](PROCESSO.md): o que eu pedi à IA, o que ela devolveu, o que eu mudei e o que ela errou.

## A página

- **Tela de início** com "PRESS START" e um terminal que "carrega" a família
- **Moedas:** cada ficha aberta pela primeira vez solta uma moeda (+1); juntando as 8, aparece uma conquista
- **Easter egg:** um herói em pixel art (desenho original) corre pelo chão; clique nele para ele pular
- **As gerações aparecem uma de cada vez**, e as linhas entre pais e filhos se desenham na tela,
  com "pacotes de dados" correndo dos pais para os filhos
- **Cursor personalizado:** uma mira que trava em volta do cartão quando o mouse passa por cima
- **Cartões discretos e do mesmo tamanho**, com leve efeito 3D e uma luz que segue o mouse
- **Ficha de personagem:** clicar em alguém abre a ficha, com geração, lado da família,
  profissão e a **rota até mim** acesa em verde na árvore
- **Barra de exploração:** ao abrir as 8 fichas, aparece a conquista "Árvore completa"
- Eu sou o jogador **P1**; minha mãe é a **P2**, a mesma "Player 2" da minha capa do álbum
- Teclado: `Enter` abre a ficha, `←` `→` passam de pessoa, `Esc` fecha
- Funciona no celular (360 px), respeita a opção "reduzir movimento" e não carrega nada de fora:
  a fonte pixel está embutida no próprio arquivo

Tudo em um único `index.html`, com HTML, CSS e JavaScript, sem bibliotecas.
