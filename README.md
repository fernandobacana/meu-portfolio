# meu-portfolio

Meu site pessoal, com quem eu sou, meus projetos separados por matéria e contato.
HTML e CSS puros, sem framework e sem JavaScript.

**No ar em:** https://fernandobacana.github.io/meu-portfolio/

## Detalhes

- **Animação do nome:** o nome aparece de baixo pra cima, em camadas, como uma peça saindo da impressora 3D.
  É só CSS: um `clip-path` animado com `steps()`, e um gradiente listrado com `background-clip: text` que imita as linhas de camada.
- **Fonte:** Archivo, que tem eixo de largura. O nome usa a versão mais larga (`wdth 125`), o resto usa a normal.
- **Responsivo:** no computador a matéria fica numa coluna e os projetos na outra; no celular vira uma coluna só.
- **Acessibilidade:** link "Pular para o conteúdo" pra quem navega pelo teclado, foco visível nos links, e a animação desliga pra quem ativou "reduzir movimento" no sistema.

## Estrutura

```
index.html   # conteúdo
style.css    # visual (as cores ficam em variáveis no começo do arquivo)
```

## Rodar localmente

É só abrir o `index.html` no navegador.

## Como adicionar um projeto novo

Copiar um bloco `<article class="projeto">` dentro da matéria certa no `index.html` e trocar nome, link e descrição.
