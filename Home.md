Welcome to the BookTrack wiki!

# Documentação
## Classes
Dentro do diretório models, temos as seguintes classes:

### Book
A classe Book é a principal classe do website e guarda todas as informações necessárias para adicionar/atualizar um livro. A classe Book tem os seguintes atributos:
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
Dentro do diretório plugins e no arquivo Routing.kt, temos as seguintes rotas:
(Note que "route("booktrack")" está definido para a maiorias do métodos GET/POST.

### get("/")
Redireciona para a url "/booktrack". 

### get
Mostra a página inicial do site, com uma lista de todos os livros já adicionados. 

### get("new")
Mostra um formulário para adicionar um novo livro.

### post
Salva um novo livro na tabela BOOKS.
       
### get("{id}")
Mostra a página de um livro específico. Além disso, mostra todos os comentários existentes para aquele livro.

### get("{id}/edit")
Mostra um formulário para editar um livro já existente.

### get("{id}/{commentId}")
Mostra um formulário para editar um comentário já existente.

### post("{id}/{commentId}")
Edita ou deleta um comentário já existente do banco COMMENTS.

### post("{id}")
Edita ou deleta um livro já existente do banco BOOKS. Além disso, se o usuário estiver colocando um novo comentário, salva esse comentário na tabela COMMENTS.

## Operações do banco de dados
### Book CRUD
```
fun allBooks(): List<Book>
```
Retorna uma lista com todos os livros no banco de dados BOOKS.

```
fun book(id: Int): Book?
```
Retorna o livro o id especificado.

```
fun addNewBook(title: String, author: String, cover: String, currentPage: Int, page: Boolean, finished: Boolean): Book?
```
Adiciona um novo livro ao banco de dados BOOKS. Retorna um objeto do tipo Book, ou null.

```
fun editBook(title: String, author: String, cover: String, currentPage: Int, page: Boolean, finished: Boolean): Boolean
```
Edita um livro já existente no banco de dados BOOKS. Retorna um booleano indicando se operação teve sucesso.
```
deleteBook(id: Int): Boolean
```
Remove um livro do banco de dados BOOKS. Retorna um booleano indicando se operação teve sucesso.

### Comment CRUD
```
fun allBookComments(bookId: Int): List<Comment>
```
Retorna uma lista com todos os comentários relacionados ao livro de id ```bookId``` no banco de dados COMMENTS.
```
fun comment(id: Int): Comment?
```
Retorna o comentário do id especificado.
```
fun addNewComment(bookId: Int, content: String): Comment?
```
Adiciona um novo comentário ao banco de dados COMMENTS. Retorna um objeto do tipo Comment, ou null.
```
fun editComment(id: Int, content: String): Boolean
```
Edita um comentário já existente no banco de dados COMMENTS. Retorna um booleano indicando se operação teve sucesso.
```
fun deleteComment(id: Int): Boolean
```
Remove um comentário do banco de dados COMMENTS. Retorna um booleano indicando se operação teve sucesso.
```
fun deleteAllBookComments(bookId: Int): Boolean
```
Remove todos os comentário relacionados ao livro de id ```bookId``` do banco de dados COMMENTS. Retorna um booleano indicando se operação teve sucesso.

# Links úteis
## Tutoriais para criar aplicação web com Ktor
- [How to Develop a Web Application With Ktor and Thymeleaf](https://betterprogramming.pub/how-to-develop-a-web-application-with-ktor-and-thymeleaf-ccbb23776252)
- [Creating a static website](https://ktor.io/docs/server-create-static-website.html)
- [Creating an interactive website](https://ktor.io/docs/server-create-interactive-website.html)

## Banco de dados
- [Database persistence with Exposed](https://ktor.io/docs/db-persistence.html)

## Ferramentas utilizadas no BookTrack
- [FreeMarker](https://ktor.io/docs/server-freemarker.html)