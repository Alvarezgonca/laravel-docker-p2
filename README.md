# Gerenciador de Categorias

Sistema simples para gerenciamento de categorias desenvolvido com Laravel 12 e Docker.

## 🚀 Tecnologias

- PHP 8.2
- Laravel 12
- MySQL 8.0
- Docker & Docker Compose
- Bootstrap 5

## 📋 Pré-requisitos

Você só precisa ter o **Docker** e o **Docker Compose** instalados na sua máquina. Não é necessário ter PHP ou Composer instalados localmente.

## 🔧 Como rodar o projeto

1. **Suba os containers:**
   ```bash
   docker compose up -d --build
   ```

2. **Instale as dependências (caso não tenha instalado automaticamente):**
   ```bash
   docker compose exec app composer install
   ```

3. **Gere a chave da aplicação:**
   ```bash
   docker compose exec app php artisan key:generate
   ```

4. **Rode as migrações do banco de dados:**
   ```bash
   docker compose exec app php artisan migrate
   ```

5. **Acesse o projeto:**
   Abra o navegador em: [http://localhost:8003](http://localhost:8003)

## 📦 Funcionalidades

O sistema possui um CRUD completo de Categorias:
- **Listar:** Visualiza todas as categorias cadastradas.
- **Criar:** Adiciona uma nova categoria (Nome e Descrição).
- **Editar:** Atualiza os dados de uma categoria existente.
- **Excluir:** Remove uma categoria do sistema.

## 🛠 Estrutura

O ambiente Docker sobe dois containers:
- `app`: Aplicação Laravel rodando na porta 8000 (exposta na 8080).
- `db`: Banco de dados MySQL.

