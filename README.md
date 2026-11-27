# Medica+ — Backend

API do **Medica+**, aplicação web responsiva para auxiliar a gestão e o monitoramento de medicamentos.

## Sobre o evento

Desenvolvido pela equipe **A Primeira de ADS** no **IFCode 2025** (12 e 13 de setembro de 2025), no IFSul Campus Sapucaia do Sul: uma maratona de 24h para criar soluções tecnológicas que facilitem a vida de pessoas da terceira idade. A equipe conquistou o **2º lugar entre 12 times**.

[Post sobre o evento](https://lnkd.in/p/dyszzht5)

Organização: Rodrigo Remor Oliveira, Alex Mulattieri Suarez Orozco e Mauricio da Silva Escobar.

## Repositórios

- **Backend** (este repositório)
- **Frontend**: [aprimeiradeads/ifcode-fe](https://github.com/aprimeiradeads/ifcode-fe)

## Tecnologias

Java 21, Spring Boot 3.5 (Web, Data JPA, Security, Validation), SQL Server, autenticação com Google e JWT, Docker.

## Estrutura

```
src/main/java/ifsul/ads/hackathon/
├── config/       # Segurança e filtro JWT
├── controller/   # Endpoints REST
├── domain/       # Entidades (Usuario, Remedio, Horario...) e DTOs
├── repository/   # Repositórios JPA
└── service/      # Regras de negócio
```

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| POST | `/users/auth` | Login com Google |
| POST | `/remedio/cadastrar` | Cadastra um medicamento |
| GET | `/remedio/listar` | Lista os medicamentos |
| GET | `/remedio/listar/{remedioId}` | Busca um medicamento |
| DELETE | `/remedio/{remedioId}` | Remove um medicamento |

## Desenvolvedores

- Diego Dexheimer Wiebbelling — [@DiegoDexheimer](https://github.com/DiegoDexheimer)
- Eduardo Rigon — [@edukatiau](https://github.com/edukatiau)
- João Pedro Marques — [@jpedro-m](https://github.com/jpedro-m)
- Matheus Moraes — [@m-matheus](https://github.com/m-matheus)
- Diogo Ramos – [@dr03ramos](https://github.com/dr03ramos)
