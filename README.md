# Movie Characters API

REST API for managing movies, characters and franchises, built with Java 14, Spring Boot, Hibernate and PostgreSQL.

## Endpoints

| Resource | CRUD | Relations |
| --- | --- | --- |
| Movies | `/movies` | Set and list the characters in a movie |
| Characters | `/characters` | |
| Franchises | `/franchises` | Set and list the movies in a franchise, list its characters |

Requests and responses use DTOs mapped with MapStruct. The tables are created by Hibernate and filled with sample data from `data.sql`.

## Database

![ERD diagram](https://user-images.githubusercontent.com/46632994/216759810-e4f005a1-5d6e-4145-9e16-61f5e46555f1.png)

## Run it

You need Java 14, Maven and PostgreSQL. Create a database called `MovieCharactersApi`, set your username and password in `src/main/resources/application.properties`, then run `mvn spring-boot:run`.

## Authors

[George Markozanis](https://github.com/markajino) and [Christos Vlachos](https://github.com/ChristosVlachos2000). Built in 2023 during IBM's onboarding bootcamp with Noroff.
