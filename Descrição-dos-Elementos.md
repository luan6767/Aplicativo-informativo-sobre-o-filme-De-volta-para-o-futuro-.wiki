# Descrição dos Elementos

## Tela Inicial

### Finalidade

Apresentar as principais informações do filme e permitir o acesso às demais telas do aplicativo.

| Elemento | Widget | Classe/Atributo/Método |
|---|---|---|
| Poster | Image | Filme.poster |
| Título | Text | Filme.titulo |
| Ano | Text | Filme.ano |
| Diretor | Text | Filme.diretor |
| Sinopse | Text | Filme.sinopse |
| Botão Enredo | Button | AbrirEnredo() |
| Botão Elenco | Button | AbrirElenco() |
| Botão Detalhes | Button | AbrirDetalhes() |
| Botão Curiosidades | Button | AbrirCuriosidades() |

## Tela de Enredo

### Finalidade

Apresentar o enredo completo do filme.

| Elemento | Widget | Classe/Atributo/Método |
|---|---|---|
| Botão voltar | Button | Voltar() |
| Imagem | Image | Filme.imagemEnredo |
| Título | Text | Filme.titulo |
| Texto do enredo | Text | Filme.enredo |
| Área de rolagem | Scroll View | Filme.enredo |

## Tela de Elenco

### Finalidade

Apresentar os atores e seus respectivos personagens.

| Elemento | Widget | Classe/Atributo/Método |
|---|---|---|
| Botão voltar | Button | Voltar() |
| Foto do ator | Image | Ator.foto |
| Nome do ator | Text | Ator.nome |
| Personagem | Text | Ator.personagem |
| Botão do site oficial | Button | AbrirSite() |
| Lista de atores | Scroll View | Filme.elenco |

## Tela de Detalhes

### Finalidade

Apresentar os dados técnicos do filme.

| Elemento | Widget | Classe/Atributo/Método |
|---|---|---|
| Botão voltar | Button | Voltar() |
| Título | Text | Filme.titulo |
| Ano | Text | Filme.ano |
| Diretor | Text | Filme.diretor |
| Gênero | Text | Filme.genero |
| Duração | Text | Filme.duracao |
| Roteiro | Text | Filme.roteiro |

## Tela de Curiosidades

### Finalidade

Apresentar fatos interessantes sobre a obra.

| Elemento | Widget | Classe/Atributo/Método |
|---|---|---|
| Botão voltar | Button | Voltar() |
| Título da curiosidade | Text | Curiosidade.titulo |
| Descrição | Text | Curiosidade.descricao |
| Imagem | Image | Curiosidade.imagem |
| Lista de curiosidades | Scroll View | Filme.curiosidades |

# Estrutura dos objetos

O aplicativo utilizará classes para representar os dados.

## Filme

Principais atributos:

- titulo
- tituloOriginal
- ano
- diretor
- genero
- duracao
- sinopse
- enredo
- poster
- elenco
- curiosidades
- siteOficial

## Ator

Principais atributos:

- nome
- personagem
- foto
- siteOficial

## Curiosidade

Principais atributos:

- titulo
- descricao
- imagem

## Carregamento dos dados

Os dados serão armazenados em arquivos JSON.

O funcionamento seguirá o fluxo:

**JSON → Objetos → Listas → Interface**

Dessa forma, as informações apresentadas pelo aplicativo não serão inseridas diretamente como textos estáticos na interface.