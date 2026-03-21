## Tema do Sistema

O **Medical Records System** é um sistema de gerenciamento de prontuários médicos voltado para clínicas e consultórios. Ele foi criado para resolver o problema comum de desorganização no controle de consultas, exames e histórico clínico de pacientes. O sistema surge como uma ferramenta essencial para otimizar esses processos e aumentar a transparência na administração médica.

Este tema é relevante pois a digitalização de prontuários ainda é um desafio para muitas clínicas de pequeno e médio porte, que ainda dependem de processos manuais e suscetíveis a erros. A centralização dessas informações em um sistema web pode impactar diretamente na qualidade do atendimento ao paciente e na eficiência operacional da clínica.

## Descrição do Sistema
 
O **Medical Records System** oferece um conjunto de funcionalidades distribuídas entre três perfis de usuário, cada um com responsabilidades bem definidas:
 
### 🔑 Administrador
O administrador possui acesso total ao sistema e é responsável pela gestão dos usuários. Ele pode:
 
- Cadastrar e gerenciar médicos e secretárias;
- Acessar todas as funcionalidades do sistema;
- Monitorar o uso geral da plataforma.
 
### 🗂️ Secretaria
A secretária é responsável pela operação administrativa da clínica. Ela pode:
 
- Cadastrar e editar pacientes;
- Cadastrar médicos;
- Agendar consultas vinculando médico e paciente;
- Realizar upload de documentos e exames dos pacientes;
- **Não possui acesso** ao conteúdo dos prontuários médicos após o upload.
 
### 👨‍⚕️ Médico
O médico é responsável pelo acompanhamento clínico dos pacientes. Ele pode:
 
- Visualizar apenas os pacientes vinculados às suas consultas;
- Registrar e atualizar prontuários médicos;
- Visualizar documentos e exames enviados pela secretaria;
- Buscar pacientes de forma rápida via busca assíncrona.

## Impacto Esperado

Com a implementação do **Medical Records System**, espera-se que clínicas e consultórios tenham um gerenciamento mais eficiente de seus pacientes e prontuários, reduzindo erros no registro de informações clínicas. O sistema permitirá que médicos e administradores acessem rapidamente o histórico de cada paciente, seus exames e documentos, melhorando a qualidade do atendimento e aumentando a segurança no armazenamento de dados sensíveis. Com isso, a clínica poderá operar de forma mais organizada e profissional.

## Requisitos Técnicos

As tecnologias utilizadas no desenvolvimento do **Medical Records System** foram definidas com base nas exigências da disciplina, nas necessidades do projeto e na familiaridade da equipe com as ferramentas:
 
- **Docker e Docker Compose:** Garantem que o projeto rode em qualquer máquina sem necessidade de configurações manuais de ambiente.
- **PHP:** Linguagem principal do projeto, utilizada no padrão MVC orientado a objetos conforme exigido pela disciplina.
- **PHPUnit:** Utilizado para criação de testes unitários, garantindo que as regras de negócio do sistema funcionem corretamente.
- **Codeception:** Utilizado para testes de aceitação, validando os fluxos completos do sistema como login e agendamento de consultas.
- **Bootstrap:** Framework CSS que agiliza o desenvolvimento da interface, fornecendo componentes responsivos prontos.
- **MySQL:** Banco de dados relacional, adequado ao modelo do sistema que possui entidades e relacionamentos bem definidos.