# PROCESSO — Árvore Genealógica

Usei o Claude (Anthropic) para montar a página da árvore e para a pesquisa. Os nomes e as
profissões da família fui eu que passei: são da minha família de verdade. A IA não inventou
nenhuma pessoa nem profissão.

## O que eu pedi à IA

Mandei uma imagem com a minha árvore (avós, pais, meu irmão e eu, com a profissão de cada um)
e fiz os pedidos abaixo, nesta ordem, do jeito que escrevi:

1. Crie uma página única (`index.html`, com HTML, CSS e JavaScript, sem bibliotecas externas)
   > com a minha árvore genealógica em três gerações: avós, pais, e eu com meu irmão. Cada pessoa
   > deve aparecer num cartão com papel na família, nome e profissão, conforme a imagem anexada.
   > Use a mesma identidade visual do meu portfólio: fundo grafite, fonte pixel e verde de
   > terminal. Destaque só o meu cartão. As gerações devem aparecer uma de cada vez, com as
   > linhas entre pais e filhos se desenhando. A página precisa funcionar em celular de 360 px e
   > desligar as animações para quem ativou "reduzir movimento".

2. **Experiência de navegação**
   > Melhore a experiência de quem vai avaliar a página: adicione um cursor personalizado igual
   > ao do meu portfólio, que trave em volta do cartão quando o mouse passar por cima. Ao clicar
   > em uma pessoa, abra uma ficha com geração, lado da família, profissão e o caminho na árvore
   > até mim. Mostre quantas pessoas a pessoa já explorou. Mantenha o desempenho leve e a
   > navegação possível também pelo teclado.

3. **Ajuste visual**
   > Deixe os cartões mais discretos: retire os ícones, reduza o tamanho do texto e use a mesma
   > largura e altura para todos os cartões de uma geração, incluindo os da mãe e do pai.


   A IA usou o modelo de pergunta da aula para cada profissão (como mudou nos últimos 20 anos
   e o que a IA deve mudar nos próximos 10).

### Como eu escreveria esses prompts hoje

Meus pedidos funcionaram, mas foram vagos ("melhore muito", "tematização correta"), e por isso
precisei de várias rodadas. Reescritos de forma profissional, ficariam assim:

1. **Página da árvore**
   > Crie uma página única (`index.html`, com HTML, CSS e JavaScript, sem bibliotecas externas)
   > com a minha árvore genealógica em três gerações: avós, pais, e eu com meu irmão. Cada pessoa
   > deve aparecer num cartão com papel na família, nome e profissão, conforme a imagem anexada.
   > Use a mesma identidade visual do meu portfólio: fundo grafite, fonte pixel e verde de
   > terminal. Destaque só o meu cartão. As gerações devem aparecer uma de cada vez, com as
   > linhas entre pais e filhos se desenhando. A página precisa funcionar em celular de 360 px e
   > desligar as animações para quem ativou "reduzir movimento".

2. **Experiência de navegação**
   > Melhore a experiência de quem vai avaliar a página: adicione um cursor personalizado igual
   > ao do meu portfólio, que trave em volta do cartão quando o mouse passar por cima. Ao clicar
   > em uma pessoa, abra uma ficha com geração, lado da família, profissão e o caminho na árvore
   > até mim. Mostre quantas pessoas a pessoa já explorou. Mantenha o desempenho leve e a
   > navegação possível também pelo teclado.

3. **Ajuste visual**
   > Deixe os cartões mais discretos: retire os ícones, reduza o tamanho do texto e use a mesma
   > largura e altura para todos os cartões de uma geração, incluindo os da mãe e do pai.

4. **Pesquisa**
   > Para as três profissões principais da minha árvore (policial civil, caminhoneiro e técnico
   > em mecatrônica), responda: como a profissão mudou no Brasil nos últimos 20 anos, e que
   > mudanças a inteligência artificial deve trazer nos próximos 10? Faça também um resumo curto
   > para as outras profissões da família. Responda em tópicos curtos, indique a fonte de cada
   > informação com o link e prefira sites do governo, de conselhos profissionais e reportagens
   > com data.

A diferença é que essas versões dizem o formato, o conteúdo, o estilo e as regras da
atividade logo no primeiro pedido, sem a IA precisar adivinhar.


## O que a IA errou

- **As linhas da árvore saíram no lugar errado.** Na primeira versão, as linhas começavam um
  pouco abaixo dos cartões e os rótulos das gerações ficavam em cima dos cartões. A IA mediu a
  posição dos cartões enquanto eles ainda estavam se mexendo na animação. Ela só percebeu
  testando, e corrigiu.
- **No celular, os rótulos das gerações ficaram errados.** O avô e a avó paternos aparecem
  embaixo da mãe no celular, então o rótulo "Geração 2" ficava no meio dos avós. A solução foi
  esconder esses rótulos no celular.
- **Ao tirar os ícones, a IA quebrou o estilo de parte dos cartões.** Ela apagou um pedaço de
  código a mais, e o papel de cada pessoa ("Avó materna", "Pai"...) ficou grande e sem
  formatação. Ela viu no teste e consertou antes de publicar.
- **A IA não conseguiu ligar o GitHub Pages sozinha.** Esse passo ficou para mim.
- **Na pesquisa, apareceram fontes fracas e informações que se contradiziam.** Algumas notícias
  diziam que o Marco Legal da IA seria votado em junho de 2026, e outras, mais recentes, diziam
  que ficou para depois das eleições. Ficou valendo a mais recente. Fontes de empresas ou de
  sites do setor foram marcadas como mais fracas no arquivo.

## O que eu aprendi

Uma página bonita precisa ser testada: várias falhas só apareceram quando a IA olhou a página
no computador e no celular. E na pesquisa, a IA traz muita coisa, mas nem tudo é confiável.
Checar a data e quem publicou faz diferença.
