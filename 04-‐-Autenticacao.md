# Autenticação

## Video
Sera apresentado em sala de aula

## Informações da entrega

### Sobre

Entrega responsável por implementar autenticação e autorização por perfil na aplicação Medical Records System.

Foram criados:

- Página de login.
- Redirecionamento pós-login por perfil do usuário.
- Páginas específicas para cada tipo de usuário.
- Áreas restritas com middlewares de acesso.
- Mensagens de feedback para login, acesso e logout.
- Cobertura de testes para os fluxos implementados.

### Criação da página de login e páginas específicas por usuário

A aplicação passou a ter uma página de login própria e páginas separadas para cada perfil autenticado:

- Administrador.
- Médico.
- Secretária.
- Paciente.

Cada perfil acessa a sua respectiva home após a autenticação.

### Mensagens de feedback ao usuário

A entrega inclui feedback visual para os principais fluxos de autenticação:

- Login com dados válidos.
- Login com dados inválidos.
- Logout realizado com sucesso.
- Redirecionamento automático ao tentar acessar áreas restritas sem autenticação.

### Autenticação do usuário (login)

O login é feito com:

- E-mail
- Senha

Ao autenticar, o sistema identifica o perfil do usuário e o redireciona para a área correta.

### Áreas restritas da aplicação

As seguintes rotas foram protegidas por autenticação e por perfil:

- `/admin`
- `/doctor`
- `/secretary`
- `/patient`

Além disso, a tela de login não deve permanecer aberta para um usuário já autenticado, sendo redirecionada para a home correta.

### Testes das funcionalidades implementadas

A entrega possui testes automatizados cobrindo os principais cenários:

1. Testes de aceitação
   - Acesso à tela de login.
   - Login com dados incorretos.
   - Login com sucesso.
   - Logout.
2. Testes de acesso
   - Rotas protegidas sem autenticação.
   - Rotas de perfil autenticado.
   - Redirecionamento de usuário autenticado ao acessar o login.
3. Testes unitários
   - Model `User`.
   - Autenticação e sessão.
   - Router, Route e Request.
   - Validações.

## PRs da Entrega

### Autenticação e área restrita

[PR epic/autenticao](https://github.com/eduardo-padilha-dev/app-medical-records-system/pull/13) - 03/05/2026

[PR FIX epic/autenticacao](https://github.com/eduardo-padilha-dev/app-medical-records-system/pull/15) - 06/05/2026

[PR REFACTOR epic/autenticacao](https://github.com/eduardo-padilha-dev/app-medical-records-system/pull/17) - 13/05/2026

## Dados dos usuários

Para os dados de usuários foi criado um populate. Neste populate são criados quatro usuários:

- Um administrador.
- Uma secretária.
- Um médico.
- Um paciente.

Para popular o banco de dados execute os seguintes comandos:

```bash
./run db:reset
./run db:populate
```

### Dados de Login Administrador

E-mail:

admin@clin.com

Senha:

password

### Dados de Login Secretária

E-mail:

secretary@clin.com

Senha:

password

### Dados de Login Médico

E-mail:

doctor@clin.com

Senha:

password

### Dados de Login Paciente

E-mail:

patient@patient.com

Senha:

password

## Testes

### PHPUnit

```bash
./run test
```

### PHPCS

```bash
./run phpcs
```

### PHPStan

```bash
./run phpstan
```

## Mais informações

Para mais informações consulte o arquivo `run` do repositório, nele constam todos os comandos simplificados do projeto.
