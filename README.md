# CRUD de Usuários — API REST com Spring Boot

API RESTful desenvolvida em **Java 17** e **Spring Boot 3** para gerenciamento de usuários (Create, Read, Update, Delete), com validação de campos via Jakarta Validation e persistência usando Spring Data JPA (H2 em memória por padrão e suporte pronto para MySQL).

## Arquitetura

```text
crud-usuarios/
├── pom.xml
└── src/main/
    ├── java/com/davidalss/usuarioapi/
    │   ├── UsuarioApiApplication.java
    │   ├── controller/UsuarioController.java
    │   ├── service/UsuarioService.java
    │   ├── repository/UsuarioRepository.java
    │   ├── model/Usuario.java
    │   └── exception/ResourceNotFoundException.java
    └── resources/
        └── application.properties
```

## Endpoints

| Método | Rota | Descrição | Status |
| :--- | :--- | :--- | :---: |
| `GET` | `/usuarios` | Lista todos os usuários | `200 OK` |
| `GET` | `/usuarios/{id}` | Busca usuário por ID | `200 OK` / `404` |
| `POST` | `/usuarios` | Cria um novo usuário | `201 Created` |
| `PUT` | `/usuarios/{id}` | Atualiza dados de um usuário | `200 OK` / `404` |
| `DELETE` | `/usuarios/{id}` | Remove um usuário | `204 No Content` |

### Exemplo de requisição

```bash
curl -X POST http://localhost:8080/usuarios \
  -H "Content-Type: application/json" \
  -d '{"nome": "David Pedro", "email": "david@exemplo.com"}'
```

## Como executar

### Pré-requisitos
- **Java 17+**
- **Maven 3.8+**

### Rodando localmente
```bash
git clone https://github.com/davidalss/crud-usuarios.git
cd crud-usuarios
mvn spring-boot:run
```

A API sobe em `http://localhost:8080` com banco H2 em memória (console disponível em `http://localhost:8080/h2-console`). Para conectar ao **MySQL**, basta ajustar `src/main/resources/application.properties`.

## Tecnologias

- Java 17
- Spring Boot 3 (Web, Data JPA, Validation)
- H2 Database / MySQL
- Maven

## Autor

**David Pedro** — [@davidalss](https://github.com/davidalss)
