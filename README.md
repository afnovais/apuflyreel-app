# Página do ApuFlyReel

Página de apresentação do app, em https://afnovais.github.io/apuflyreel-app/. É HTML puro, sem etapa de compilação: o que está na branch `gh-pages` é o que vai ao ar, um ou dois minutos depois do push.

**Este repositório é público.** Nada de senha, e-mail pessoal, voo real ou plano que ainda não foi anunciado.

## Onde fica cada coisa

- `textos.js`: todos os textos da página e as perguntas (`PERGUNTAS`), sempre na ordem **pt, es, fr, en, de, it**. É o arquivo para editar no dia a dia.
- `index.html`: estrutura, visual e o script de língua, vídeo e som. Cada `data-t="chave"` puxa um texto de `textos.js`.
- `ajuda/`: "Como usar", uma página por assunto (`?lang=` igual ao resto). O botão "?" do app abre estas páginas pelo nome: **não renomear nem apagar**. As páginas, `textos.js` e `video/` são gerados no repositório do app (`web3d/tools/ajuda/`): editar lá e gerar de novo. À mão, aqui: `ajuda.css` e `ajuda.js` (mudou vídeo ou foto, aumentar o `V`). `tela/` são fotos das telas do app, com voos inventados.
- `privacidade.html` e `privacidade.js`: política de privacidade nas seis línguas, com a data em `DATA`. As lojas apontam para `privacidade.html`.
- `img/`: imagens, bandeiras e, por língua, `promo-<língua>.mp4` (vídeo da Play Store com narração, em 720p; começa mudo), `voo-<língua>.mp4`, `amigos-<língua>.mp4` (voo em grupo), `moldura-<língua>.mp4` (4:5, com a moldura da Sol), `marcas-<língua>.mp4` (um voo trocando de marca), `vela-<língua>.webp` e `selete-<língua>.webp`. `topo.webp`/`topo-cel.webp` e os vídeos do topo `topo.mp4`/`topo-cel.mp4` mostram a mesma cena: mudou um, refazer o outro. `termicas.webp` é o fundo da seção de térmicas. `link.jpg` (1200×630) é a figura que aparece ao mandar o link.

`?lang=de` abre direto numa língua. Sem isso, vale a última escolhida ou a do aparelho; língua desconhecida abre em inglês.

## Antes de publicar: aumentar o `?v=`

O navegador guarda os arquivos por 10 minutos ou mais. Quem já visitou podia receber a página nova com o `textos.js` antigo e ver a página sem textos. Mudou `textos.js`, `privacidade.js`, imagem ou vídeo: trocar **todos** os `?v=N` de `index.html` e `privacidade.html` pelo número seguinte.

## Mudanças comuns

- **Texto:** mudar as seis línguas da mesma chave. **Pergunta nova:** mais um item em `PERGUNTAS`.
- **Lançamento na loja:** chave `soon` em `textos.js` e o botão correspondente em `index.html` (hoje é só texto, sem link).
- **Seção nova (por exemplo, planos):** copiar uma `<section>`, criar as chaves e, se for o caso, o link no `<nav>`.
- **O app passou a coletar ou acessar outra coisa:** atualizar `privacidade.js` e a data **antes** de publicar a versão do app, e conferir as respostas de `PERGUNTAS`.
- **Imagens e vídeos novos:** as ferramentas ficam no repositório do app, em `web3d/tools/pagina/`.

## Regras

- Só aparece equipamento de fabricante que autorizou. Hoje: **Sol, Gin, Triple Seven, Flow e Little Cloud** (velas) e **Sol, Woody Valley e Kortel** (seletes). Autorização dada vale para tudo, menos o que o fabricante excluir. Marca nova entra depois da autorização, e as chaves `gs` e `fs` dizem quais são.
- O crédito dos mapas no rodapé é exigência de licença.
- Os voos mostrados são inventados e identificados como demonstração.
- O vídeo é um trecho em **10×** (uma térmica e uma descendente), não o voo inteiro: com o voo todo em 30 s o vário soa mal.

## Ver no computador

`python -m http.server 8741` nesta pasta e abrir http://127.0.0.1:8741.
