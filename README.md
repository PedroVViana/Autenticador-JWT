# API de Autenticação com JWT

API completa de autenticação usando Spring Boot, Spring Security e JWT, seguindo arquitetura limpa e boas práticas.

## 🚀 Funcionalidades

- ✅ **Registro de usuários** - Criação de novas contas
- ✅ **Login** - Autenticação com JWT
- ✅ **JWT** - Tokens seguros para autenticação
- ✅ **Rotas protegidas** - Endpoints que requerem autenticação
- ✅ **Senha criptografada** - BCrypt para segurança
- ✅ **Roles** - Sistema de permissões (USER, ADMIN)
- ✅ **Validação** - Validação de dados de entrada
- ✅ **Tratamento de exceções** - Handler global para erros

## 🛠️ Stack Tecnológica

- **Spring Boot 3.2.0**
- **Spring Security** - Autenticação e autorização
- **JWT (jjwt 0.12.3)** - Tokens de autenticação
- **Spring Data JPA** - Persistência de dados
- **H2 Database** - Banco em memória (desenvolvimento)
- **MySQL** - Suporte para produção
- **BCrypt** - Criptografia de senhas
- **Lombok** - Redução de boilerplate
- **Validation** - Validação de dados

## 📁 Estrutura do Projeto

```
src/main/java/com/autenticador/
├── domain/
│   ├── entity/
│   │   └── User.java
│   └── enums/
│       └── Role.java
├── repository/
│   └── UserRepository.java
├── service/
│   ├── AuthService.java
│   └── UserService.java
├── controller/
│   ├── AuthController.java
│   ├── UserController.java
│   └── AdminController.java
├── security/
│   ├── SecurityConfig.java
│   ├── JwtTokenProvider.java
│   └── JwtAuthenticationFilter.java
├── dto/
│   ├── RegisterRequest.java
│   ├── LoginRequest.java
│   ├── AuthResponse.java
│   └── UserResponse.java
└── exception/
    ├── BusinessException.java
    └── GlobalExceptionHandler.java
```

## 🔧 Configuração

### application.properties

```properties
# JWT Configuration
jwt.secret=suaChaveSecretaSuperSeguraParaJWT
jwt.expiration=86400000  # 24 horas em milissegundos
```

**⚠️ IMPORTANTE**: Altere a chave secreta do JWT em produção!

## 📡 Endpoints

### Públicos (sem autenticação)

#### POST `/api/auth/register`
Registra um novo usuário.

**Request:**
```json
{
  "username": "usuario",
  "email": "usuario@email.com",
  "password": "senha123"
}
```

**Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "type": "Bearer",
  "username": "usuario",
  "email": "usuario@email.com",
  "role": "USER"
}
```

#### POST `/api/auth/login`
Autentica um usuário existente.

**Request:**
```json
{
  "username": "usuario",
  "password": "senha123"
}
```

**Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "type": "Bearer",
  "username": "usuario",
  "email": "usuario@email.com",
  "role": "USER"
}
```

### Protegidos (requerem autenticação)

#### GET `/api/users/me`
Retorna informações do usuário autenticado.

**Headers:**
```
Authorization: Bearer {token}
```

**Response:**
```json
{
  "id": 1,
  "username": "usuario",
  "email": "usuario@email.com",
  "role": "USER",
  "active": true,
  "createdAt": "2024-01-01T10:00:00",
  "updatedAt": "2024-01-01T10:00:00"
}
```

### Admin (requerem role ADMIN)

#### GET `/api/admin/users`
Lista todos os usuários (apenas ADMIN).

#### GET `/api/admin/users/{id}`
Retorna um usuário específico (apenas ADMIN).

#### GET `/api/users`
Lista todos os usuários (apenas ADMIN).

#### GET `/api/users/{id}`
Retorna um usuário específico (apenas ADMIN).

## 🔐 Segurança

- **BCrypt**: Senhas são criptografadas antes de serem armazenadas
- **JWT**: Tokens assinados e com expiração
- **Spring Security**: Configuração de segurança robusta
- **Roles**: Sistema de permissões baseado em roles
- **Validação**: Validação de dados de entrada

## 🚀 Como Executar

1. Clone o repositório
2. Configure o `application.properties` se necessário
3. Execute:
```bash
mvn spring-boot:run
```

A API estará disponível em `http://localhost:8080`

## 📝 Exemplo de Uso

### 1. Registrar um usuário
```bash
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "admin",
    "email": "admin@email.com",
    "password": "senha123"
  }'
```

### 2. Fazer login
```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "admin",
    "password": "senha123"
  }'
```

### 3. Acessar rota protegida
```bash
curl -X GET http://localhost:8080/api/users/me \
  -H "Authorization: Bearer {seu_token_aqui}"
```

## 🎯 Próximos Passos

- [ ] Refresh Token
- [ ] Logout
- [ ] Recuperação de senha
- [ ] Atualização de perfil
- [ ] Testes unitários e de integração
- [ ] Documentação com Swagger/OpenAPI

## 📄 Licença

Este projeto é um exemplo educacional.

