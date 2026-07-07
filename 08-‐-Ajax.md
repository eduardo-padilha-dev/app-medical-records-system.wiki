# 4.5 - AJAX

# Atualização Assíncrona de Agendamentos com AJAX

## Vídeo Explicativo

> [vídeo da apresentação.](https://youtu.be/cGQO3rkkuag)
(https://youtu.be/cGQO3rkkuag)

---

# Informações da entrega

## Sobre

Esta entrega tem como objetivo implementar a atualização assíncrona do status dos agendamentos utilizando **AJAX (Asynchronous JavaScript and XML)** no sistema **Medical Records System**.

Antes desta implementação, qualquer alteração realizada no status de um agendamento exigia que o usuário recarregasse toda a página para visualizar as mudanças.

Com a utilização do AJAX, a comunicação entre o navegador e o servidor passou a ocorrer de forma assíncrona, permitindo que apenas as informações necessárias fossem enviadas e recebidas, sem recarregar toda a interface da aplicação.

Além disso, foi implementado um mecanismo de **Polling**, responsável por consultar periodicamente o servidor e atualizar automaticamente os status exibidos aos usuários.

---

# Foram criados/entregues

## Implementação do AJAX

- Implementação de atualização assíncrona utilizando **Fetch API**.
- Comunicação entre JavaScript e PHP utilizando requisições HTTP.
- Atualização do status do agendamento sem recarregar a página.
- Retorno das informações em formato **JSON**.

---

## Atualização Automática (Polling)

Foi implementado um mecanismo de consulta automática ao servidor.

A cada **5 segundos**, a aplicação realiza uma nova requisição para verificar se houve alteração nos agendamentos cadastrados.

Caso exista alguma modificação, apenas os elementos alterados são atualizados na interface, sem necessidade de atualizar toda a página.

---

## Rotas

Foram adicionadas novas rotas responsáveis pela comunicação entre o navegador e o servidor.

### Atualização do Status

```http
POST /appointments/{id}/status
```

Responsável por receber o novo status enviado pelo JavaScript e atualizar o banco de dados.

### Consulta dos Status

```http
GET /appointments/status
```

Responsável por retornar todos os status dos agendamentos em formato JSON para atualização automática da interface.

---

## Controller

Foram implementados dois novos métodos no **AppointmentsController**.

### updateStatus()

Responsável por:

- localizar o agendamento;
- validar as permissões do usuário;
- atualizar o status no banco de dados;
- retornar uma resposta JSON indicando sucesso ou erro.

### status()

Responsável por:

- consultar os agendamentos do usuário logado;
- retornar apenas os dados necessários (ID e Status);
- fornecer as informações consumidas pelo Polling.

---

## JavaScript

Toda a lógica foi implementada em um arquivo JavaScript separado da View, seguindo as boas práticas de organização do projeto.

Entre as funcionalidades implementadas estão:

- captura do evento **change** do campo de status;
- envio das alterações utilizando **Fetch API**;
- tratamento das respostas em JSON;
- atualização automática da interface;
- consulta periódica ao servidor utilizando **setInterval()**.

---

## Interface

A View passou a possuir identificadores únicos através do atributo:

```html
data-id
```

Esse atributo permite que o JavaScript identifique exatamente qual elemento da tela deve ser atualizado quando uma alteração ocorrer.

Dessa forma, apenas o status alterado é modificado, sem necessidade de reconstruir toda a página.

---

# Conceitos Utilizados

## AJAX

AJAX (Asynchronous JavaScript and XML) é uma técnica utilizada para realizar comunicação assíncrona entre o navegador e o servidor.

Essa abordagem permite enviar e receber informações sem recarregar toda a página, proporcionando uma experiência mais fluida ao usuário.

Atualmente, apesar do nome, normalmente os dados são transmitidos utilizando o formato **JSON**, substituindo o XML utilizado originalmente.

**Referência**

GARRETT, Jesse James. *Ajax: A New Approach to Web Applications*. Adaptive Path, 2005.

---

## Fetch API

A Fetch API é uma interface moderna do JavaScript utilizada para realizar requisições HTTP.

Ela substitui o antigo XMLHttpRequest, oferecendo uma sintaxe mais simples e baseada em Promises.

Nesta implementação foi utilizada para enviar o novo status do agendamento ao servidor e receber respostas em formato JSON.

**Referência**

MDN Web Docs. **Fetch API**.

https://developer.mozilla.org/docs/Web/API/Fetch_API

---

## JSON

JSON (JavaScript Object Notation) é um formato leve para troca de dados entre aplicações.

Foi utilizado como formato de comunicação entre o navegador e o servidor devido à sua simplicidade e facilidade de interpretação pelo JavaScript.

Exemplo:

```json
{
    "success": true,
    "status": "confirmed"
}
```

**Referência**

ECMA International.

ECMA-404 — The JSON Data Interchange Syntax.

---

## Polling

Polling é uma técnica utilizada para consultar periodicamente o servidor em busca de novas informações.

Nesta implementação, a aplicação realiza uma consulta a cada cinco segundos para verificar se houve alteração nos status dos agendamentos.

Essa abordagem permite manter as informações atualizadas mesmo quando vários usuários estão utilizando o sistema simultaneamente.

**Referência**

FIELDING, Roy T.

Architectural Styles and the Design of Network-based Software Architectures.

University of California, Irvine, 2000.

---

# Fluxo da Implementação

A implementação segue o seguinte fluxo:

1. O usuário altera o status do agendamento.

2. O JavaScript detecta a alteração através do evento **change**.

3. É enviada uma requisição AJAX utilizando **Fetch API**.

4. A rota recebe a requisição.

5. O Controller valida as permissões do usuário.

6. O banco de dados é atualizado.

7. O Controller retorna uma resposta JSON.

8. O JavaScript interpreta a resposta.

9. A interface é atualizada sem recarregar a página.

10. A cada cinco segundos, o Polling consulta novamente o servidor para verificar novas alterações.

---

# Pull Request

**Atualização Assíncrona utilizando AJAX**

> Inserir aqui o link da Pull Request desta entrega.

---

# Dados dos usuários

O projeto inclui um script de **populate**, responsável por criar usuários de exemplo para realização dos testes.

Para recriar completamente o banco de dados execute:

```bash
./run db:reset
./run db:populate
```

Os usuários criados possuem as seguintes credenciais:

## Administrador

**E-mail**

```
admin@clin.com
```

**Senha**

```
password
```

## Secretária

**E-mail**

```
secretary@clin.com
```

**Senha**

```
password
```

## Médico

**E-mail**

```
doctor@clin.com
```

**Senha**

```
password
```

## Paciente

**E-mail**

```
patient@patient.com
```

**Senha**

```
password
```

---

# Testes

## PHPUnit

```bash
./run test
```

## PHPCS

```bash
./run phpcs
```

## PHPStan

```bash
./run phpstan
```

---

# Mais informações

Esta implementação demonstra a utilização de comunicação assíncrona entre cliente e servidor utilizando **AJAX**, **Fetch API**, **JSON** e **Polling**.

A solução permite que diferentes usuários visualizem as alterações realizadas nos agendamentos sem necessidade de recarregar a página, proporcionando uma interface mais dinâmica e uma melhor experiência de utilização.

Toda a implementação foi desenvolvida seguindo a arquitetura **MVC** utilizada pelo projeto, mantendo a separação entre **Views**, **Controllers**, **Models** e arquivos JavaScript.