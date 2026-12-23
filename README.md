# Web API em ASP.NET Core

API REST em C# com CRUD de pessoas, duas versões documentadas no Swagger, geração de token JWT e testes com NUnit.

![Documentação da versão 1 no Swagger](docs/telas/swagger-v1.webp)

## O que faz

- CRUD de pessoas em `/api/v1/person` e `/api/v2/person`, com persistência em SQLite.
- Versionamento da API, com um documento do Swagger para cada versão.
- Geração de token JWT em `/api/v1/auth`, com usuário fixo de exemplo.
- Quatro testes de unidade do controller de pessoas (NUnit e Moq).

A validação do token e os endpoints de funcionário (`/api/v1/employee`) ficaram como parte em andamento.

| Versão 2 | Consulta de uma pessoa |
|---|---|
| ![Swagger da versão 2](docs/telas/swagger-v2.webp) | ![Resposta da consulta](docs/telas/consulta-pessoa.webp) |

## O que pratiquei

Separação em camadas (domínio, aplicação, infraestrutura e controllers), Entity Framework Core com migrations, AutoMapper, injeção de dependência, versionamento de API, documentação com Swagger e testes com dublês.

Escolhi o Swagger pela familiaridade que ganhei no curso: ele gera a documentação junto com o código, permite testar os endpoints pelo navegador e deixa as versões lado a lado, o que facilita evoluir a API sem quebrar quem já a consome.

## Tecnologias

.NET 8, ASP.NET Core, Entity Framework Core 8.0.4 (SQLite), AutoMapper 13.0.1, Swashbuckle 6.5.0, JWT Bearer 8.0.4, NUnit 3.14 e Moq 4.20.

## Como rodar

Com o SDK do .NET 8 instalado:

```bash
git clone https://github.com/E-A-D-S/API.git
cd API/WebApi/WebApi
dotnet run
```

Abra http://localhost:5255/swagger. Se tiver apenas um SDK mais novo, defina a variável `DOTNET_ROLL_FORWARD=Major` antes de rodar.

Testes, a partir da pasta `WebApi`:

```console
$ dotnet test TestProject1/TestProject1.csproj
Passed!  - Failed:     0, Passed:     4, Skipped:     0, Total:     4
```

## Estrutura

```
WebApi/WebApi/
  Controllers/        v1, v2 e autenticação
  Domain/             modelos, DTOs e contratos
  Aplication/         mapeamentos, serviços, view models e Swagger
  Infraestrutura/     contexto e repositórios
  Migrations/         migrations do EF Core
WebApi/TestProject1/  testes NUnit
Imagens/              passo a passo com DBeaver e Visual Studio
```

## Vendo o banco no DBeaver

O banco é o arquivo `WebApi/WebApi/ConnectionContext.db`. No DBeaver, crie uma conexão SQLite e aponte para ele.

| Nova conexão | Escolha do SQLite |
|---|---|
| ![Nova conexão no DBeaver](<Imagens/Nova Conexão Dbeaver.png>) | ![Seleção do SQLite](<Imagens/Selecione o Sql.Lite.png>) |
| **Arquivo do banco** | **Tabelas** |
| ![Abrindo o arquivo do banco](<Imagens/Abrindo Arquivo do banco de dados.png>) | ![Tabelas do banco](<Imagens/Abrindo Tabelas para ver o banco de dados.png>) |

## No Visual Studio

| Projeto | Executar os testes | Testes aprovados |
|---|---|---|
| ![Pastas do projeto](<Imagens/Pastas projeto.png>) | ![Menu Executar Testes](<Imagens/Executar teste.png>) | ![Gerenciador de testes](<Imagens/Teste Em Andamento.png>) |

## Referências que usei

- [Documentando sua API REST com Swagger](https://www2.decom.ufop.br/terralab/documentando-sua-api-rest-com-swagger/)
- [Versionamento de API](https://br.hubspot.com/blog/marketing/versionamento-de-api)
- [O que é versionamento de API e as melhores práticas](https://www.sensedia.com.br/post/o-que-e-versionamento-de-api-e-as-melhores-praticas)

## Sobre o projeto

Feito em abril de 2024, como projeto de curso. Projeto de estudo mantido como registro; as versões são as da época.

Em 2026 reorganizei o repositório, revisando os dados de exemplo e a documentação, com IA como ferramenta de apoio nessa revisão.
