# Upload de Arquivos - Exames (Relação 1xN)

## Vídeo Explicativo

---

## Informações da entrega

### Sobre

Entrega responsável por implementar a funcionalidade de upload de laudos/exames médicos no sistema Medical Records System, demonstrando manipulação segura de arquivos e relação 1xN (Um Paciente possui vários Exames anexados).

Foram criados/entregues:
* **Criação de Modelos e Serviços:** Modelos `Exam` e `ExamType`, em conjunto com a classe isolada `ExamUploadService` para responsabilidade única no trato de arquivos.
* **Demonstração Prática no Sistema (Relação 1xN):**
  * **Upload de arquivos:** Interface para anexar exames diretamente ao prontuário de um paciente.
  * **Apresentação dos arquivos:** Visualização do exame em PDF renderizado diretamente no navegador.
  * **Remoção de arquivo:** Deleção do registro de exame via interface com feedback visual.
* **Imagem no Filesystem:** * Armazenamento físico dos arquivos no servidor (organizados pela rota dinâmica `/public/assets/uploads/exams/paciente_{id}/`).
  * Na remoção do registro no sistema, o arquivo físico é automaticamente e permanentemente excluído do Filesystem para não gerar lixo.
* **Validações Necessárias no Backend (Segurança):**
  * **Tamanho e Formato:** Bloqueio nativo no backend permitindo apenas uploads no formato PDF (`application/pdf`) com tamanho máximo de 5MB.
  * **Tratamento de upload malicioso:** O sistema descarta o nome original do arquivo enviado pelo usuário e gera um hash único via backend forçando a extensão segura (`exam_hashunico.pdf`), impedindo a execução de scripts embutidos.

---

### PRs da Entrega

Upload de Exames (PRs relacionados a esta entrega)


---

## Dados dos usuários

O projeto inclui um script de populate que cria usuários de exemplo (administrador, secretária, médico e paciente). Para testar a funcionalidade de exames, recomenda-se acessar com o perfil de Médico (para anexar) ou Paciente (para visualizar os próprios exames).

Para popular o banco de dados execute os seguintes comandos:
```bash
./run db:reset  
./run db:populate