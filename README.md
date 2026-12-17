# Sistema de Empréstimo de Filmes

Aplicação web para acompanhar empréstimos de filmes, desenvolvida como projeto CRUD em ASP.NET Core MVC.

## Tecnologias

- ASP.NET Core 8 e C#
- Entity Framework Core 8
- SQL Server

## Requisitos

- .NET 8 SDK
- Instância do SQL Server

## Como executar

1. Configure a conexão com o banco na chave `ConnectionStrings:DefautConnection` em `EmprestimoFilmes/appsettings.json` ou `appsettings.Development.json`.
2. Restaure as dependências e aplique as migrations:

   ```bash
   dotnet restore EmprestimoFilmes.sln
   dotnet ef database update --project EmprestimoFilmes
   ```

3. Inicie a aplicação:

   ```bash
   dotnet run --project EmprestimoFilmes
   ```

O endereço local será exibido no terminal. Mantenha credenciais reais fora dos arquivos versionados.