# 4.4 - Relação NxN

# Relação Muitos para Muitos (NxN)

## Vídeo Explicativo

> Adicionar o link do vídeo após a gravação.

---

# Informações da entrega

## Sobre

Esta entrega tem como objetivo implementar a funcionalidade de relacionamento **Muitos para Muitos (NxN)** no sistema **Medical Records System**.

O relacionamento NxN permite que uma entidade esteja associada a diversas ocorrências de outra entidade e, ao mesmo tempo, que essa segunda entidade também possa estar relacionada a diversas ocorrências da primeira. Para representar esse tipo de relacionamento foi utilizada uma **tabela intermediária (Pivot Table)**, responsável por armazenar as associações entre as entidades.

A implementação foi realizada utilizando o relacionamento **BelongsToMany**, fornecido pelo ActiveRecord do framework, permitindo manipular as relações de forma simples e organizada.

---

## Foram criados/entregues

### Implementação da Relação NxN

- Implementação do relacionamento Muitos para Muitos utilizando **BelongsToMany**.
- Criação da tabela intermediária responsável pelo armazenamento das relações entre as entidades.
- Implementação das operações de cadastro, consulta e remoção das relações.

### Demonstração Prática no Sistema (Relação NxN)

Durante a demonstração serão apresentadas as seguintes funcionalidades:

- Cadastro de uma nova relação entre as entidades.
- Visualização das relações cadastradas.
- Remoção de uma relação existente.
- Exclusão de registros considerando suas dependências.

### Banco de Dados

A funcionalidade utiliza uma tabela intermediária para representar o relacionamento Muitos para Muitos.

Essa abordagem permite:

- eliminar redundância de dados;
- manter a normalização do banco;
- garantir a integridade entre as entidades relacionadas;
- facilitar futuras consultas e manutenções.

### Framework

A implementação utiliza a classe **BelongsToMany**, responsável por abstrair toda a lógica do relacionamento NxN.

Entre as funcionalidades disponibilizadas estão:

- criação da relação;
- consulta das entidades relacionadas;
- remoção da relação;
- sincronização das associações.

### Integridade dos Dados

Para garantir a consistência das informações, a aplicação utiliza **chaves estrangeiras** e **índices únicos (Unique Index)**, impedindo a criação de registros duplicados e preservando a integridade referencial do banco de dados.

---

# Conceitos Utilizados

## Relação Muitos para Muitos (NxN)

Segundo Silberschatz, Korth e Sudarshan, um relacionamento Muitos para Muitos ocorre quando várias ocorrências de uma entidade podem estar associadas a várias ocorrências de outra entidade, sendo normalmente implementado por meio de uma tabela intermediária.

**Referência**

SILBERSCHATZ, Abraham; KORTH, Henry F.; SUDARSHAN, S. **Sistema de Banco de Dados**. 7. ed. Rio de Janeiro: LTC, 2020. Capítulo 6 – Modelo Entidade-Relacionamento.

---

## Índice Único (Unique Index)

A aplicação utiliza índices únicos para impedir que registros duplicados sejam inseridos em campos que devem possuir valores exclusivos. Esse mecanismo garante maior integridade dos dados e melhora o desempenho das consultas.

**Referência**

SILBERSCHATZ, Abraham; KORTH, Henry F.; SUDARSHAN, S. **Sistema de Banco de Dados**. 7. ed. Rio de Janeiro: LTC, 2020. Capítulo 14 – Indexação.

---

# Pull Request

**Relação Muitos para Muitos (NxN)**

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

Para mais informações consulte o arquivo **run** presente no repositório. Nele encontram-se todos os comandos simplificados para execução da aplicação, criação do banco de dados, execução dos testes automatizados e ferramentas de análise estática de código.