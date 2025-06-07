# Documentação do Projeto: Culinary-API
**IFRN – Campus Caicó**  
**Alunos:** Arthur Alves dos Santos e Artur Dantas de Medeiros
---

## 1. Visão Geral

**Tecnologia Utilizada:**
- Python
- FastAPI
- Uvicorn
- Pydantic
- SqlAlchemy

**Descrição:** Implementação de uma API voltada à publicação e interação com receitas culinárias..  
**Objetivo:** Criar uma plataforma colaborativa onde usuários possam descobrir, publicar, avaliar e comentar receitas culinárias de forma simples e prática.

---

## 2. Descrição Detalhada do Projeto

**O que é projeto?**  
Uma API para publicação de receitas culinárias para facilitar o dia a dia de cozinha do usuário, com o fim de acabar com momentos pensativos sobre o que cozinhar naquele momento. Com isso, tirar dúvidas, avaliar e descobrir novos pratos feitos por outras pessoas no mundo. Portanto, transformando-se em uma espécie de rede social de receitas, onde o usuário também poderá publicar suas receitas.

### 2.1 Funcionalidades Principais


#### 1.Receitas

| Método | Endpoint         | Descrição                          |
|--------|------------------|----------------------------------|
| GET    | /Receitas/{nome} | Pesquisa receitas pelo nome       |
| GET    | /Receitas        | Mostra todas as receitas          |
| POST   | /Receitas        | Cadastrar suas receitas           |
| DELETE | /Receitas        | Deletar suas receitas             |
| PUT    | /Receitas        | Altera algo na sua receita cadastrada |



#### 2.Usuarios

| Método | Endpoint   | Descrição                    |
|--------|------------|------------------------------|
| POST   | /Usuarios  | Cadastra uma conta            |
| DELETE | /Usuarios  | Deletar uma conta             |
| PUT    | /Usuarios  | Alterar algum atributo da conta |



#### 3.Login

| Método | Endpoint | Descrição                 |
|--------|----------|---------------------------|
| POST   | /Login   | Retorna um token de login |



#### 4.Avaliacoes

| Método | Endpoint            | Descrição                                          |
|--------|---------------------|----------------------------------------------------|
| GET    | /Avaliacoes/{nome_receita} | Mostra a avaliação de uma receita pesquisada pelo nome |
| GET    | /Avaliacoes/{nome_receita}/{nome_usuario}| Mostra a avaliação de um usuário em uma receita pesquisados pelos nomes|
| POST   | /Avaliacoes            | Cadastra avaliação de uma receita                    |
| DELETE | /Avaliacoes            | Deletar avaliação de uma receita                      |
| PUT    | /Avaliacoes            | Alterar a avaliação de uma receita                    |


#### 5.Comentarios

| Método | Endpoint            | Descrição                                         |
|--------|---------------------|---------------------------------------------------|
| GET    | /Comentarios/{nome_receita} | Mostra os comentários de uma receita            |
| GET    | /Comentarios/{nome_receita}/{nome_usuario}| Mostra os comentários de um usuário em uma receita pesquisados pelos nomes    |
| POST   | /Comentarios           | Cadastra comentários de uma receita                |
| DELETE | /Comentarios           | Deletar um comentário de uma receita               |
| PUT    | /Comentarios           | Altera um comentário                                |



#### 6.Favoritos

| Método | Endpoint   | Descrição                          |
|--------|------------|----------------------------------|
| GET    | /Favoritos | Mostra todas as receitas favoritadas |
| POST   | /Favoritos | Cadastra uma receita como favorito  |
| DELETE | /Favoritos | Remove uma receita dos favoritos    |

### 2.2 Arquitetura do Código

```Culinary-API/
├── main.py            # Lógica da API e Inicialização
├── models.py          # Modelos com Pydantic/SQLALCHEMY
```

---

## 3. Etapas de Entrega (Cronograma Detalhado)

- **Etapa 1: (25/05/2025)** Criar estrutura Inicial do Projeto 
- **Etapa 2: (01/06/2025)** Criar todas as rotas
- **Etapa 3: (05/06/2025)** Verificar se todas as rotas funcionando certo e coloca tudo na branch main
- **Etapa 4: (22/06/2025)** Armazena os dados em um banco de dados
- **Etapa 5: (20/07/2025)** Fazer integração da API com uma ia
