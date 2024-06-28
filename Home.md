Welcome to the BookTrack wiki!

# Links úteis
## Tutoriais para criar aplicação web com Ktor
- [How to Develop a Web Application With Ktor and Thymeleaf](https://betterprogramming.pub/how-to-develop-a-web-application-with-ktor-and-thymeleaf-ccbb23776252)
- [Creating a static website](https://ktor.io/docs/server-create-static-website.html)
- [Creating an interactive website](https://ktor.io/docs/server-create-interactive-website.html)

## Banco de dados
- [Database persistence with Exposed](https://ktor.io/docs/db-persistence.html)

## Ferramentas utilizadas no BookTrack
- [FreeMarker](https://ktor.io/docs/server-freemarker.html)

# Documentação
## Classes
### Book
A classe Book é a principal classe do webisite e guarda todas as informações necessárias para adicionar/atualizar um livro. A classe Book tem os seguintes atributos:
- id: Int (id do livro)
- title: String (título do livro)
- author: String (autor do livro)
- cover: String (link de uma imagem que será a capa do livro)
- currentPage: Int (página atual que o usuário está na leitura)
- page: Boolean (um booleano indicando se o progresso de leitura deve ser feito por páginas (true) ou capítulos (false))
- finished: Boolean (um booleano indicando se o livro está lido (true) ou não (false))

### Comment
A classe comentário está atrelada à classe livro, pois dentro da página de cada livro, é possível publicar comentários sobre aquele livro específico. A classe Comment tem os seguintes atributos:
- id: Int (id do comentário)
- bookId: Int (id do livro ao qual o comentário está associado)
- content: String (o conteúdo do comentário)

## Rotas


## Operações do banco de dados