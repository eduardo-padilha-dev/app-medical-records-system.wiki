# Autenticação e CRUD de Prontuários

## Video


## Informações da entrega

### Sobre

Entrega responsável por implementar o CRUD de prontuários (medical records) no sistema Medical Records System.

Foram criados/entregues:

- Interfaces para criação, edição, visualização e listagem de prontuários.
- Ações para exclusão de prontuários com confirmação do usuário.
- Proteção de rotas e restrição de acesso por perfil (médico/paciente).
- Mensagens de feedback para operações (criação, atualização, exclusão, acesso negado).
- Cobertura de testes para os fluxos principais.

### Criação das páginas e áreas por perfil

A aplicação passou a expor páginas e ações específicas para o gerenciamento de prontuários, acessíveis conforme o perfil:

- Médico: criar, listar, visualizar, editar e excluir prontuários dos seus pacientes.
- Paciente: visualizar seus próprios prontuários (leitura somente).

Cada perfil é redirecionado para a sua área após a autenticação quando aplicável.

### Mensagens de feedback ao usuário

A entrega inclui feedback visual para os principais fluxos:

- Prontuário criado com sucesso.
- Erros de validação no formulário de criação/edição.
- Prontuário atualizado com sucesso.
- Prontuário removido com sucesso.
- Redirecionamento ao tentar acessar áreas restritas sem autorização.

### Autenticação do usuário (login)

O login é realizado por e-mail e senha. Ao autenticar, o sistema identifica o perfil (médico ou paciente) e apresenta as opções correspondentes.

### Áreas restritas da aplicação

As seguintes rotas/areas foram protegidas por autenticação e por perfil:

- `/doctor/medical_records` (ações de médico)
- `/patient/medical_records` (visualização do paciente)

Além disso, a tela de login redireciona automaticamente usuários já autenticados para sua home correta.

### Testes das funcionalidades implementadas

A entrega possui testes automatizados cobrindo os principais cenários:

1. Testes de aceitação
   - Acesso às telas de listagem e criação de prontuários.
   - Criação com dados inválidos e válidos.
   - Visualização de um prontuário.
   - Edição e exclusão com feedback.

## PRs da Entrega

- CRUD Prontuários (PRs relacionados a esta entrega)
https://github.com/eduardo-padilha-dev/app-medical-records-system/pull/23

## Dados dos usuários

O projeto inclui um script de populate que cria usuários de exemplo (administrador, secretária, médico e paciente). O populate atual insere apenas usuários e perfis — não há inserção automática de prontuários no populate padrão.

Para popular o banco de dados execute:

```bash
./run db:reset
./run db:populate
```

Os usuários criados pelo populate têm as seguintes credenciais de exemplo:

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
