# Entrega: CRUD de Prontuários

**Vídeo**
- **Explicativo:** https://youtu.be/Bfj0dzQsN8s

**Informações da Entrega**
- **Sobre:** Entrega do CRUD de Prontuários (Medical Records) no sistema.
- **Funcionalidades entregues:**
  - **Criação:** Criar novo prontuário médico.
  - **Listagem:** Listar todos os prontuários.
  - **Visualização:** Visualizar detalhes de um prontuário específico.
  - **Atualização:** Editar informações de um prontuário.
  - **Exclusão:** Remover prontuários do sistema.
- **PRs da Entrega:** CRUD Prontuários
https://github.com/eduardo-padilha-dev/app-medical-records-system/pull/23

**Dados dos usuários**
- **Populate:** Para os dados de usuários e prontuários foram criados populates; esse populate cria três usuários: dois médicos e um paciente. Para um dos médicos foram criados quatro prontuários e para o outro médico foi criado um prontuário. Para popular o banco de dados execute:

```bash
./run db:reset
./run db:populate
```
- **Dados de Login Médico com 4 Prontuários**  
  - **CPF:** 12345678901  
  - **SENHA:** password123
- **Dados de Login Médico com 1 Prontuário**  
  - **CPF:** 12345678902  
  - **SENHA:** password123
- **Dados de Login Paciente**  
  - **CPF:** 10987654321  
  - **SENHA:** password123

**Testes**
- **PHPUnit:**
```bash
./run test
```
- **PHPCS:**
```bash
./run phpcs
```
- **PHPStan:**
```bash
./run phpstan
```

**Mais informações**
- **Arquivo de referência:** Consulte o arquivo `run` do repositório, nele constam todos os comandos simplificados do projeto.
