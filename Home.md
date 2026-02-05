# ProjetoFlow - Documentação Completa

## Índice
1. [[Visão Geral](https://claude.ai/chat/f8b9860e-f953-4bf7-a3ac-9f31a08ae0e8#vis%C3%A3o-geral)](#visão-geral)
2. [[Atores do Sistema](https://claude.ai/chat/f8b9860e-f953-4bf7-a3ac-9f31a08ae0e8#atores-do-sistema)](#atores-do-sistema)
3. [[Diagrama de Casos de Uso](https://claude.ai/chat/f8b9860e-f953-4bf7-a3ac-9f31a08ae0e8#diagrama-de-casos-de-uso)](#diagrama-de-casos-de-uso)
4. [[Modelo de Dados](https://claude.ai/chat/f8b9860e-f953-4bf7-a3ac-9f31a08ae0e8#modelo-de-dados)](#modelo-de-dados)
5. [[Casos de Uso Detalhados](https://claude.ai/chat/f8b9860e-f953-4bf7-a3ac-9f31a08ae0e8#casos-de-uso-detalhados)](#casos-de-uso-detalhados)
   - [[UC01 - Realizar Cadastro](https://claude.ai/chat/f8b9860e-f953-4bf7-a3ac-9f31a08ae0e8#uc01---realizar-cadastro)](#uc01---realizar-cadastro)
   - [[UC02 - Fazer Login](https://claude.ai/chat/f8b9860e-f953-4bf7-a3ac-9f31a08ae0e8#uc02---fazer-login)](#uc02---fazer-login)
   - [[UC03 - Lançar Edital](https://claude.ai/chat/f8b9860e-f953-4bf7-a3ac-9f31a08ae0e8#uc03---lan%C3%A7ar-edital)](#uc03---lançar-edital)
   - [[UC04 - Submeter Projeto](https://claude.ai/chat/f8b9860e-f953-4bf7-a3ac-9f31a08ae0e8#uc04---submeter-projeto)](#uc04---submeter-projeto)
   - [[UC05 - Avaliar Submissões](https://claude.ai/chat/f8b9860e-f953-4bf7-a3ac-9f31a08ae0e8#uc05---avaliar-submiss%C3%B5es)](#uc05---avaliar-submissões)
6. [[Diagramas de Sequência](https://claude.ai/chat/f8b9860e-f953-4bf7-a3ac-9f31a08ae0e8#diagramas-de-sequ%C3%AAncia)](#diagramas-de-sequência)
7. [[Requisitos](https://claude.ai/chat/f8b9860e-f953-4bf7-a3ac-9f31a08ae0e8#requisitos)](#requisitos)

---

## Visão Geral

### Propósito
O **ProjetoFlow** é uma plataforma web facilitadora para submissões de projetos de pesquisa e inovação em instituições de ensino e pesquisa. O sistema gerencia todo o ciclo de vida de propostas de projetos, desde a publicação de editais até a avaliação e aprovação das submissões.

### Escopo
Este documento abrange todos os casos de uso identificados no sistema, detalhando:
- Fluxos principais e alternativos
- Pré-condições e pós-condições
- Requisitos funcionais e não funcionais
- Estrutura de dados
- Interações entre componentes

### Definições e Acrônimos
- **CRUD**: Create, Read, Update, Delete (Criar, Ler, Atualizar, Deletar)
- **RF**: Requisito Funcional
- **RNF**: Requisito Não Funcional
- **LGPD**: Lei Geral de Proteção de Dados

---

## Atores do Sistema

### 1. Pesquisador
**Descrição**: Usuário que submete propostas de projetos de pesquisa e inovação, acompanha o status de suas submissões e interage com a instituição.

**Responsabilidades**:
- Realizar cadastro no sistema
- Submeter propostas de projetos
- Editar propostas antes do fechamento do edital
- Acompanhar status das submissões
- Visualizar editais disponíveis

### 2. Instituição (Gerente)
**Descrição**: Representante institucional responsável pela gestão dos editais e avaliação das propostas submetidas.

**Responsabilidades**:
- Gerenciar editais (criar, editar, publicar, encerrar)
- Avaliar propostas submetidas
- Atualizar status das submissões
- Gerenciar colaboradores

### 3. Avaliador
**Descrição**: Especialista responsável por analisar e atribuir notas às propostas de projetos submetidas.

**Responsabilidades**:
- Avaliar propostas atribuídas
- Atribuir notas baseadas em critérios do edital
- Fornecer pareceres técnicos
- Recomendar aprovação ou rejeição

### 4. Administrador
**Descrição**: Responsável pela gestão do sistema e cadastro de instituições.

**Responsabilidades**:
- Cadastrar instituições no sistema
- Gerenciar usuários e permissões
- Manter configurações do sistema

---

## Diagrama de Casos de Uso

![Diagrama de Casos de Uso](https://github.com/user-attachments/assets/49b21c16-cc66-462e-9fa3-791b59dfd8d2)

### Principais Casos de Uso por Ator:

**Pesquisador**:
- Realizar Cadastro na Plataforma
- Submeter Projetos
- Verificar Status das Submissões

**Gerente (Instituição)**:
- Lançar Edital
- Manter Edital
- Cadastrar Avaliadores
- Manter Avaliadores

**Avaliador**:
- Avaliar e Atribuir Nota da Avaliação

**Administrador**:
- Cadastrar Instituição
- Manter Instituição

---

## Modelo de Dados

### Diagrama de Classes
![Diagrama de Classes](https://github.com/user-attachments/assets/0cc8b807-db17-4e34-a00b-42a3853f0d7b)

### Modelo Lógico
![Modelo Lógico](https://github.com/user-attachments/assets/950ad593-7502-4c7f-9c5f-ee7a45b395ab)

### Principais Entidades:

#### USER
- `id` (PK)
- `nome`
- `email`
- `senha`
- `tipo_perfil` (PESQUISADOR, INSTITUIÇÃO, AVALIADOR, ADMINISTRADOR)
- `cpf`
- `lattes`
- `orc_id`
- `data_nascimento`
- `telefone`
- `instituicao_id` (FK)
- `created_at`
- `updated_at`

#### INSTITUICAO
- `id` (PK)
- `nome`
- `sigla`
- `cnpj`
- `tipo`
- `telefone`
- `email`
- `site`
- `created_at`
- `updated_at`

#### PROJETO
- `id` (PK)
- `titulo`
- `descricao`
- `data_inicio`
- `data_fim`
- `status` (EM_ELABORACAO, SUBMETIDA, EM_AVALIACAO, APROVADA, REJEITADA)
- `orcamento`
- `coordenador_id` (FK → USER)
- `area_conhecimento_id` (FK)
- `created_at`
- `updated_at`

#### PUBLICACAO (Edital)
- `id` (PK)
- `titulo`
- `resumo`
- `ano`
- `dia`
- `url`
- `user_id` (FK)
- `projeto_id` (FK)
- `tipo_publicacao_id` (FK)
- `created_at`
- `updated_at`

#### AVALIACAO
- `id` (PK)
- `nota`
- `parecer`
- `data_avaliacao`
- `avaliador_id` (FK → USER)
- `projeto_id` (FK)
- `created_at`
- `updated_at`

#### AREA_CONHECIMENTO
- `id` (PK)
- `nome`
- `codigo`
- `descricao`
- `created_at`
- `updated_at`

#### Relacionamentos:
- Um **USER** pode estar associado a uma **INSTITUIÇÃO**
- Um **PROJETO** possui um coordenador (**USER**)
- Um **PROJETO** pode ter múltiplas **AVALIAÇÕES**
- Uma **AVALIAÇÃO** é realizada por um avaliador (**USER**)
- Um **PROJETO** pertence a uma **ÁREA DE CONHECIMENTO**
- Uma **PUBLICAÇÃO** (Edital) está associada a projetos

---

## Casos de Uso Detalhados

## UC01 - Realizar Cadastro

### Descrição
Permite que novos pesquisadores realizem cadastro no sistema.

### Ator Principal
Pesquisador não cadastrado

### Pré-condições
- O pesquisador não possui cadastro no sistema
- O sistema está disponível e acessível

### Pós-condições
- Novo pesquisador cadastrado no sistema
- Usuário pode realizar login

### Requisitos Relacionados
RF001, RF011, RNF010

### Fluxo Principal
1. Pesquisador acessa a página inicial do sistema
2. Sistema exibe opção "Realizar Cadastro"
3. Sistema apresenta formulário com campos:
   - Nome completo
   - CPF
   - Instituição
   - Área de pesquisa
   - Titulação
   - Email
   - Telefone
   - Senha
   - Confirmação de senha
4. Pesquisador preenche todos os campos obrigatórios
5. Pesquisador aceita os termos de uso e política de privacidade (LGPD)
6. Pesquisador clica em "Cadastrar"
7. Sistema valida os dados inseridos
8. Sistema verifica se o email não está cadastrado
9. Sistema criptografa a senha
10. Sistema registra o novo usuário no banco de dados
11. Sistema exibe mensagem de sucesso
12. Sistema redireciona para página de login

### Fluxos Alternativos

#### FA01 - Dados inválidos
- No passo 8, se algum dado estiver inválido:
  - Sistema exibe mensagem de erro específica para cada campo
  - Sistema mantém os dados já preenchidos
  - Pesquisador corrige os dados
  - Retorna ao passo 7

#### FA02 - Email já cadastrado
- No passo 9, se o email já estiver cadastrado:
  - Sistema exibe mensagem "Email já cadastrado no sistema"
  - Sistema oferece opção de recuperar senha
  - Caso de uso é encerrado

#### FA03 - Senhas não conferem
- No passo 8, se senha e confirmação não coincidirem:
  - Sistema exibe mensagem "As senhas não conferem"
  - Pesquisador corrige as senhas
  - Retorna ao passo 7

#### FA04 - CPF já cadastrado
- No passo 8, se CPF já estiver cadastrado:
  - Sistema exibe mensagem "CPF já cadastrado no sistema"
  - Sistema oferece opção de recuperar acesso
  - Caso de uso é encerrado

### Fluxos de Exceção

#### FE01 - Erro na conexão com banco de dados
- No passo 11, se houver erro ao salvar no banco:
  - Sistema exibe mensagem "Erro ao processar cadastro. Tente novamente."
  - Sistema registra o erro em log
  - Caso de uso é encerrado

### Requisitos Especiais
- Senha deve ter no mínimo 8 caracteres, incluindo letras, números e caracteres especiais
- CPF deve ser validado através de algoritmo de verificação
- Todos os dados pessoais devem ser tratados conforme LGPD
- Interface deve ser responsiva (RNF013)

### Diagrama de Sequência
![Realizar Cadastro](https://github.com/user-attachments/assets/16c34fd9-a87d-4d4e-8781-633ccc6b51b6)

---

## UC02 - Fazer Login

### Descrição
Permite que usuários cadastrados acessem o sistema com suas credenciais e permissões específicas.

### Ator Principal
Usuário cadastrado

### Atores Secundários
Sistema de autenticação

### Pré-condições
- Usuário possui cadastro ativo no sistema
- Sistema está disponível

### Pós-condições
- Usuário autenticado no sistema
- Sessão de usuário criada
- Acesso concedido conforme perfil do usuário

### Requisitos Relacionados
RF011, RNF008

### Fluxo Principal
1. Usuário acessa a página de login do sistema
2. Sistema exibe formulário de login com campos:
   - Email
   - Senha
   - Opção "Lembrar-me"
3. Usuário preenche email e senha
4. Usuário clica em "Entrar"
5. Sistema valida o formato dos dados
6. Sistema verifica as credenciais no banco de dados
7. Sistema verifica se a conta está ativa
8. Sistema cria sessão para o usuário
9. Sistema redireciona para dashboard conforme perfil:
   - **Pesquisador**: Dashboard com submissões e editais disponíveis
   - **Instituição**: Dashboard com submissões para avaliar e gestão de editais

### Fluxos Alternativos

#### FA01 - Credenciais inválidas
- No passo 6, se credenciais estiverem incorretas:
  - Sistema incrementa contador de tentativas falhas
  - Sistema exibe mensagem "Email ou senha incorretos"
  - Sistema não indica qual campo está incorreto (segurança)
  - Se contador < 5, retorna ao passo 3
  - Se contador = 5, executa FE01

### Fluxos de Exceção

#### FE01 - Conta bloqueada por tentativas
- Após 5 tentativas inválidas:
  - Sistema bloqueia temporariamente a conta por 30 minutos
  - Sistema envia email notificando o bloqueio
  - Sistema exibe mensagem "Conta temporariamente bloqueada. Tente novamente em 30 minutos"
  - Caso de uso é encerrado

#### FE02 - Conta inativa
- No passo 7, se conta estiver inativa:
  - Sistema exibe mensagem "Conta inativa. Entre em contato com o suporte"
  - Caso de uso é encerrado

#### FE03 - Sessão expirada
- Durante uso do sistema, se sessão expirar:
  - Sistema salva estado atual (se possível)
  - Sistema redireciona para login
  - Sistema exibe mensagem "Sua sessão expirou. Faça login novamente"

---

## UC03 - Lançar Edital

### Descrição
Permite que a instituição crie, edite, publique e gerencie editais para submissão de propostas de projetos.

### Ator Principal
Instituição (Gerente)

### Atores Secundários
Sistema de notificação

### Pré-condições
- Usuário autenticado como Instituição
- Usuário possui permissão para gerenciar editais

### Pós-condições
- Edital criado/atualizado no sistema
- Pesquisadores notificados (se publicado)
- Edital disponível para submissões (se publicado)

### Requisitos Relacionados
RF003, RF012, RNF009

### Fluxo Principal - Criar Novo Edital

1. Instituição acessa menu "Editais"
2. Sistema exibe lista de editais existentes
3. Instituição clica em "Novo Edital"
4. Sistema apresenta formulário com campos:
   - Título do edital
   - Número/Código do edital
   - Descrição detalhada
   - Objetivo
   - Áreas de conhecimento aceitas
   - Público-alvo
   - Data de abertura
   - Data de encerramento
   - Prazo de avaliação
   - Valor total disponível (opcional)
   - Documentos exigidos
   - Critérios de avaliação
   - Anexos (arquivo do edital completo)
   - Status (Rascunho/Publicado/Encerrado)
5. Instituição preenche os campos obrigatórios
6. Instituição anexa documento completo do edital (PDF)
7. Instituição define configurações de formulário de submissão (RF002):
   - Campos personalizados
   - Campos obrigatórios/opcionais
   - Tipos de anexos aceitos
8. Instituição clica em "Salvar como Rascunho" ou "Publicar"
9. Sistema valida todos os campos obrigatórios
10. Sistema verifica se não há conflito de datas
11. Sistema salva o edital no banco de dados
12. Se status = "Publicado":
    - Sistema envia notificação por email para todos os pesquisadores cadastrados (RF012)
    - Sistema exibe edital na lista de editais ativos
13. Sistema exibe mensagem de sucesso
14. Sistema retorna para lista de editais

### Fluxos Alternativos

#### FA01 - Editar edital existente
- No passo 3, instituição seleciona edital existente e clica em "Editar":
  - Sistema carrega dados do edital
  - Sistema exibe formulário preenchido
  - Instituição modifica campos desejados
  - Instituição clica em "Salvar Alterações"
  - Sistema valida alterações
  - Se edital já possui submissões, sistema exibe aviso sobre impacto das mudanças
  - Sistema salva alterações
  - Se houver mudanças significativas, sistema notifica pesquisadores que já submeteram
  - Continua no passo 13

#### FA02 - Encerrar edital
- No passo 3, instituição seleciona edital ativo e clica em "Encerrar":
  - Sistema solicita confirmação
  - Sistema verifica se há submissões pendentes
  - Sistema exibe contagem de submissões
  - Instituição confirma encerramento
  - Sistema altera status para "Encerrado"
  - Sistema bloqueia novas submissões
  - Sistema bloqueia edição de submissões existentes (RF004)
  - Sistema notifica pesquisadores com submissões em elaboração
  - Continua no passo 13

#### FA03 - Excluir edital
- No passo 3, instituição seleciona edital e clica em "Excluir":
  - Sistema verifica se edital possui submissões
  - Se possui submissões, sistema exibe mensagem "Não é possível excluir edital com submissões. Considere encerrá-lo."
  - Se não possui submissões:
    - Sistema solicita confirmação
    - Instituição confirma exclusão
    - Sistema remove edital do banco de dados
    - Sistema exibe mensagem de sucesso
  - Continua no passo 14

#### FA04 - Visualizar edital
- No passo 3, instituição clica em edital para visualizar:
  - Sistema exibe todos os detalhes do edital
  - Sistema exibe estatísticas: número de submissões, taxa de aprovação, etc.
  - Sistema oferece opções: Editar, Encerrar
  - Instituição pode retornar à lista ou realizar outra ação

### Fluxos de Exceção

#### FE01 - Datas inválidas
- No passo 10, se datas forem inconsistentes:
  - Sistema exibe mensagem "Data de encerramento deve ser posterior à data de abertura"
  - Sistema destaca campos com erro
  - Retorna ao passo 5

#### FE02 - Arquivo muito grande
- No passo 6, se arquivo exceder 50MB (RNF002):
  - Sistema exibe mensagem "Arquivo excede tamanho máximo de 50MB"
  - Sistema solicita novo arquivo
  - Retorna ao passo 6

#### FE03 - Formato de arquivo inválido
- No passo 6, se formato não for aceito:
  - Sistema exibe mensagem "Formato não aceito. Use PDF, DOC, DOCX"
  - Sistema solicita novo arquivo
  - Retorna ao passo 6

#### FE04 - Erro ao enviar notificações
- No passo 12, se houver falha no envio de emails:
  - Sistema registra erro em log
  - Sistema salva edital mesmo assim
  - Sistema exibe mensagem "Edital publicado, mas houve erro no envio de algumas notificações"
  - Sistema oferece opção de reenviar notificações

### Requisitos Especiais
- Sistema deve validar datas automaticamente (RNF009)
- Alertas devem ser enviados quando prazos estiverem próximos (RNF009)
- Edital encerrado não pode ser reaberto sem perder submissões
- Todas as ações devem ser registradas em log de auditoria (RF014)
- Interface deve permitir visualização prévia do edital antes da publicação

### Diagrama de Sequência
![Cadastrar Instituição](https://github.com/user-attachments/assets/105ef5cf-ef86-4da4-b831-860a4ce59cce)

---

## UC04 - Submeter Projeto

### Descrição
Permite que pesquisadores criem e submetam propostas de projetos de pesquisa e inovação em resposta a editais publicados.

### Ator Principal
Pesquisador

### Atores Secundários
- Sistema de notificação
- Sistema de armazenamento de arquivos

### Pré-condições
- Pesquisador autenticado no sistema
- Existe pelo menos um edital publicado e aberto
- Edital não está encerrado

### Pós-condições
- Proposta criada/atualizada no sistema
- Status da proposta registrado
- Instituição notificada (se proposta foi submetida)
- Arquivos anexados armazenados

### Requisitos Relacionados
RF003, RF004, RF005, RF012, RNF002

### Fluxo Principal - Criar Nova Proposta

1. Pesquisador acessa menu "Minhas Propostas"
2. Sistema exibe lista de propostas do pesquisador com seus status
3. Pesquisador clica em "Nova Proposta"
4. Sistema exibe lista de editais abertos
5. Pesquisador seleciona edital desejado
6. Sistema verifica se pesquisador já tem proposta para este edital
7. Sistema carrega formulário configurado para o edital (RF002)
8. Sistema apresenta formulário com campos:
   - Título do projeto
   - Resumo executivo (máx. 500 palavras)
   - Palavras-chave
   - Área de conhecimento
   - Objetivos gerais
   - Objetivos específicos
   - Justificativa
   - Metodologia
   - Cronograma de execução
   - Orçamento detalhado
   - Resultados esperados
   - Referências bibliográficas
   - Equipe do projeto:
     - Coordenador
     - Colaboradores (nome, formação, papel)
   - Campos personalizados (conforme edital)
9. Pesquisador preenche os campos do formulário
10. Pesquisador anexa documentos obrigatórios:
    - Projeto completo (PDF)
    - Currículo do coordenador
    - Outros documentos conforme edital
11. Pesquisador clica em "Salvar Rascunho" ou "Submeter Proposta"
12. Sistema valida todos os campos obrigatórios
13. Sistema valida tamanho e formato dos arquivos (RNF002)
14. Se "Salvar Rascunho":
    - Sistema salva proposta com status "Em elaboração"
    - Sistema exibe mensagem "Proposta salva com sucesso"
15. Se "Submeter Proposta":
    - Sistema solicita confirmação
    - Pesquisador confirma submissão
    - Sistema verifica se edital ainda está aberto
    - Sistema altera status para "Submetida"
    - Sistema registra data/hora da submissão
    - Sistema gera protocolo único de submissão
    - Sistema envia email de confirmação ao pesquisador (RF012)
    - Sistema notifica instituição sobre nova submissão (RF012)
    - Sistema exibe mensagem com número de protocolo
16. Sistema retorna para lista de propostas

### Fluxos Alternativos

#### FA01 - Editar proposta em elaboração
- No passo 3, pesquisador seleciona proposta com status "Em elaboração" e clica em "Editar":
  - Sistema carrega dados da proposta
  - Sistema exibe formulário preenchido
  - Sistema verifica se edital ainda está aberto
  - Se edital encerrou:
    - Sistema exibe mensagem "Edital encerrado. Não é possível editar"
    - Sistema permite apenas visualização
    - Caso de uso é encerrado
  - Se edital aberto:
    - Pesquisador modifica campos desejados
    - Pesquisador pode adicionar/remover anexos
    - Pesquisador clica em "Salvar" ou "Submeter"
    - Continua no passo 12

#### FA02 - Editar proposta submetida (antes do encerramento)
- No passo 3, pesquisador seleciona proposta com status "Submetida" e clica em "Editar":
  - Sistema verifica se edital ainda está aberto
  - Se edital encerrou (RF004):
    - Sistema exibe mensagem "Edital encerrado. Proposta não pode mais ser editada"
    - Sistema permite apenas visualização
    - Caso de uso é encerrado
  - Se edital aberto:
    - Sistema exibe aviso "Você está editando uma proposta já submetida"
    - Sistema cria nova versão da proposta (RF010)
    - Pesquisador realiza alterações
    - Pesquisador clica em "Submeter Nova Versão"
    - Sistema mantém histórico de versões anteriores
    - Sistema atualiza data/hora da última submissão
    - Sistema notifica instituição sobre atualização
    - Continua no passo 16

#### FA03 - Visualizar proposta
- No passo 3, pesquisador clica em proposta para visualizar (RF005):
  - Sistema exibe todos os detalhes da proposta
  - Sistema exibe status atual:
    - Em elaboração
    - Submetida
    - Em avaliação
    - Aprovada
    - Rejeitada
  - Sistema exibe histórico de mudanças de status
  - Sistema exibe protocolo (se submetida)
  - Sistema exibe comentários da avaliação (se houver)
  - Se status permitir, sistema oferece opção de editar
  - Pesquisador pode baixar comprovante de submissão
  - Pesquisador pode retornar à lista

#### FA04 - Excluir proposta
- No passo 3, pesquisador seleciona proposta com status "Em elaboração" e clica em "Excluir":
  - Sistema solicita confirmação
  - Sistema exibe aviso "Esta ação não pode ser desfeita"
  - Pesquisador confirma exclusão
  - Sistema remove proposta do banco de dados
  - Sistema remove arquivos anexados
  - Sistema registra ação em log de auditoria (RF014)
  - Sistema exibe mensagem de sucesso
  - Continua no passo 2

### Fluxos de Exceção

#### FE01 - Campos obrigatórios não preenchidos
- No passo 12, se campos obrigatórios estiverem vazios:
  - Sistema exibe mensagem "Preencha todos os campos obrigatórios"
  - Sistema destaca campos vazios em vermelho
  - Sistema rola página até primeiro campo vazio
  - Retorna ao passo 9

#### FE02 - Arquivo muito grande
- No passo 13, se arquivo exceder 50MB (RNF002):
  - Sistema exibe mensagem "Arquivo [nome] excede tamanho máximo de 50MB"
  - Sistema remove arquivo da lista de anexos
  - Sistema solicita novo arquivo
  - Retorna ao passo 10

#### FE03 - Formato de arquivo inválido
- No passo 13, se formato não for aceito:
  - Sistema exibe mensagem "Formato de arquivo não aceito: [extensão]"
  - Sistema lista formatos aceitos: PDF, DOC, DOCX, XLS, XLSX
  - Sistema remove arquivo da lista
  - Retorna ao passo 10

#### FE04 - Edital encerrado durante submissão
- No passo 15, se edital foi encerrado enquanto pesquisador preenchia:
  - Sistema exibe mensagem "O edital foi encerrado. Não é mais possível submeter propostas"
  - Sistema oferece opção de salvar como rascunho
  - Sistema não permite submissão
  - Caso de uso é encerrado

#### FE05 - Proposta duplicada
- No passo 6, se pesquisador já tem proposta submetida para este edital:
  - Sistema exibe mensagem "Você já possui uma proposta submetida para este edital"
  - Sistema oferece opções: Visualizar proposta existente ou Voltar
  - Caso de uso é encerrado

#### FE06 - Erro no upload de arquivo
- No passo 10, se houver falha no upload:
  - Sistema exibe mensagem "Erro ao fazer upload do arquivo. Tente novamente"
  - Sistema mantém outros dados preenchidos
  - Sistema registra erro em log
  - Pesquisador tenta novo upload
  - Retorna ao passo 10

#### FE07 - Erro ao enviar notificações
- No passo 15, se houver falha no envio de emails:
  - Sistema registra proposta mesmo assim
  - Sistema registra erro em log
  - Sistema exibe mensagem "Proposta submetida com sucesso, mas houve erro no envio de notificações"
  - Sistema oferece opção de reenviar confirmação

### Diagrama de Sequência
![Submeter Projeto](https://github.com/user-attachments/assets/aef69a96-d3ca-4c60-ae5b-fb797a0a977f)

---

## UC05 - Avaliar Submissões

### Descrição
Permite que a instituição ou avaliadores avaliem propostas submetidas, atribuam notas, forneçam pareceres e atualizem o status das submissões.

### Ator Principal
Instituição / Avaliador

### Atores Secundários
Sistema de notificação

### Pré-condições
- Usuário autenticado como Instituição ou Avaliador
- Existem propostas submetidas para avaliação
- Proposta possui status "Submetida" ou "Em avaliação"

### Pós-condições
- Avaliação registrada no sistema
- Status da proposta atualizado
- Pesquisador notificado sobre resultado
- Log de auditoria atualizado

### Requisitos Relacionados
RF006, RF007, RF012, RF014

### Fluxo Principal - Avaliar Proposta

1. Avaliador/Instituição acessa menu "Avaliar Submissões"
2. Sistema exibe lista de propostas com filtros:
   - Por edital
   - Por status (Submetida, Em avaliação)
   - Por área de conhecimento
   - Por data de submissão
3. Sistema exibe para cada proposta:
   - Protocolo
   - Título
   - Pesquisador responsável
   - Data de submissão
   - Status atual
   - Prazo de avaliação
4. Avaliador seleciona proposta para avaliar
5. Sistema altera status da proposta para "Em avaliação" (se ainda não estiver)
6. Sistema exibe interface de avaliação com:
   - Dados completos da proposta
   - Todos os arquivos anexados (para download)
   - Formulário de avaliação estruturado
7. Avaliador analisa a proposta e documentos
8. Avaliador preenche formulário de avaliação:
   - **Critérios de avaliação** (conforme definido no edital):
     - Relevância científica (nota 0-10)
     - Viabilidade metodológica (nota 0-10)
     - Adequação do orçamento (nota 0-10)
     - Qualificação da equipe (nota 0-10)
     - Impacto esperado (nota 0-10)
   - Nota final (calculada automaticamente ou manual)
   - Parecer detalhado (texto livre, campo obrigatório)
   - Pontos fortes (texto livre)
   - Pontos fracos (texto livre)
   - Recomendações (texto livre, opcional)
   - **Decisão final**:
     - Aprovar
     - Rejeitar
     - Solicitar complementação
9. Sistema valida preenchimento de campos obrigatórios
10. Avaliador clica em "Salvar Avaliação"
11. Sistema solicita confirmação da decisão
12. Avaliador confirma
13. Sistema salva avaliação no banco de dados
14. Sistema atualiza status da proposta conforme decisão (RF006):
    - Se "Aprovar": status = "Aprovada"
    - Se "Rejeitar": status = "Rejeitada"
    - Se "Solicitar complementação": status = "Em complementação"
15. Sistema registra data/hora da avaliação
16. Sistema registra avaliador em log de auditoria (RF014)
17. Sistema envia notificação por email ao pesquisador (RF012):
    - Decisão da avaliação
    - Parecer (se apropriado compartilhar)
    - Próximos passos
18. Sistema exibe mensagem de sucesso
19. Sistema retorna para lista de submissões

### Fluxos Alternativos

#### FA01 - Salvar avaliação parcial
- No passo 10, avaliador clica em "Salvar Rascunho":
  - Sistema salva avaliação parcial
  - Sistema mantém status "Em avaliação"
  - Sistema NÃO notifica pesquisador
  - Sistema exibe mensagem "Avaliação salva como rascunho"
  - Avaliador pode retornar depois para completar
  - Caso de uso é encerrado

#### FA02 - Solicitar complementação
- No passo 8, avaliador seleciona "Solicitar complementação":
  - Avaliador preenche campos indicando o que precisa ser complementado
  - Avaliador define prazo para complementação
  - Sistema altera status para "Em complementação"
  - Sistema notifica pesquisador com solicitações específicas
  - Sistema bloqueia temporariamente nova avaliação até complementação
  - Pesquisador recebe notificação e pode editar proposta
  - Após complementação, proposta retorna para status "Submetida"
  - Sistema notifica instituição sobre complementação enviada
  - Continua no passo 18

#### FA03 - Visualizar histórico
- No passo 4, avaliador clica em "Histórico":
  - Sistema exibe todas as versões da proposta (RF010)
  - Sistema exibe avaliações parciais salvas
  - Sistema exibe histórico de mudanças de status
  - Sistema exibe comunicações trocadas (RF009)
  - Avaliador pode comparar versões
  - Avaliador retorna à avaliação atual

#### FA04 - Filtrar e buscar
- No passo 2, avaliador aplica filtros:
  - Sistema atualiza lista conforme critérios
  - Sistema exibe contagem de resultados
  - Sistema permite exportar lista filtrada
  - Sistema permite ordenar por diferentes campos
  - Avaliador pode limpar filtros e reiniciar

### Fluxos de Exceção

#### FE01 - Campos obrigatórios não preenchidos
- No passo 9, se campos obrigatórios estiverem vazios:
  - Sistema exibe mensagem "Preencha todos os campos obrigatórios da avaliação"
  - Sistema destaca campos vazios
  - Retorna ao passo 8

#### FE02 - Notas fora do intervalo
- No passo 9, se notas estiverem fora do intervalo 0-10:
  - Sistema exibe mensagem "Nota deve estar entre 0 e 10"
  - Sistema destaca campo com erro
  - Retorna ao passo 8

#### FE03 - Proposta já avaliada
- No passo 4, se proposta já foi avaliada por outro avaliador:
  - Sistema exibe aviso "Esta proposta já foi avaliada"
  - Sistema mostra avaliação existente
  - Sistema permite visualização mas não edição
  - Caso de uso é encerrado

#### FE04 - Prazo de avaliação vencido
- No passo 1, sistema identifica prazos vencidos:
  - Sistema destaca propostas com prazo vencido em vermelho
  - Sistema envia alerta automático para instituição (RNF009)
  - Avaliação ainda pode ser realizada

#### FE05 - Erro ao enviar notificação
- No passo 17, se houver falha no envio de email:
  - Sistema registra avaliação mesmo assim
  - Sistema registra erro em log
  - Sistema exibe mensagem "Avaliação salva, mas houve erro no envio da notificação"
  - Sistema oferece opção de reenviar notificação
  - Continua no passo 18

#### FE06 - Arquivo da proposta corrompido
- No passo 6, se arquivo não puder ser aberto:
  - Sistema exibe mensagem "Erro ao acessar arquivo. Entre em contato com o pesquisador"
  - Sistema permite enviar mensagem ao pesquisador (RF009)
  - Sistema marca proposta como "Problema técnico"
  - Caso de uso é interrompido

### Diagramas de Sequência
![Avaliar e Atribuir Notas](https://github.com/user-attachments/assets/59ab99ca-5a67-4e2b-bbeb-77c9ff5bed35)
![Cadastrar Avaliador](https://github.com/user-attachments/assets/4bd060d7-1a1a-4525-8652-7cd2f8ec2479)

---

## Diagramas de Sequência

### 1. Verificar Status das Submissões
![Verificar Status](https://github.com/user-attachments/assets/a7a53ce0-ca4d-4df0-9fa9-0a7ad5f6fe68)

**Fluxo**:
1. Pesquisador acessa dashboard de projetos
2. Interface lista projetos atribuídos ao pesquisador
3. Sistema busca projetos no banco de dados
4. Retorna lista de projetos com status
5. Pesquisador seleciona projeto específico
6. Interface abre detalhes do projeto
7. Sistema busca projeto específico
8. Retorna informações detalhadas (status, avaliações, histórico)
9. Interface exibe detalhes, formulário de avaliação e histórico
10. Pesquisador pode visualizar projeto em diferentes status (em avaliação, aprovado, reprovado)

### 2. Fluxo Completo de Submissão de Projeto
O diagrama de sequência completo mostra todas as interações desde a criação até a avaliação final de um projeto.

---

## Requisitos

### Requisitos Funcionais (RF)

- **RF001**: O sistema deve permitir cadastro de pesquisadores
- **RF002**: O sistema deve permitir configuração personalizada de formulários de submissão por edital
- **RF003**: O sistema deve permitir gerenciamento completo de editais (CRUD)
- **RF004**: O sistema deve bloquear edição de propostas após encerramento do edital
- **RF005**: O sistema deve permitir acompanhamento de status das submissões
- **RF006**: O sistema deve permitir avaliação de propostas com atribuição de notas
- **RF007**: O sistema deve permitir múltiplas avaliações por proposta
- **RF009**: O sistema deve permitir comunicação entre instituição e pesquisador
- **RF010**: O sistema deve manter histórico de versões das propostas
- **RF011**: O sistema deve implementar autenticação segura
- **RF012**: O sistema deve enviar notificações por email
- **RF014**: O sistema deve registrar todas as ações em log de auditoria

### Requisitos Não Funcionais (RNF)

- **RNF002**: Arquivos anexados não devem exceder 50MB
- **RNF008**: Sistema de autenticação deve ser seguro e criptografado
- **RNF009**: Sistema deve enviar alertas automáticos quando prazos estiverem próximos
- **RNF010**: Dados pessoais devem ser tratados conforme LGPD
- **RNF013**: Interface deve ser responsiva e acessível em dispositivos móveis

---

## Considerações Técnicas

### Segurança
- Senhas criptografadas
- Proteção contra SQL Injection
- Validação de dados no cliente e servidor
- Sessões seguras com timeout
- Bloqueio após tentativas falhas de login
- Conformidade com LGPD

### Notificações
- Email de confirmação de cadastro
- Email de submissão de proposta
- Email de mudança de status
- Alertas de prazos próximos
- Notificações de novas submissões para instituição

### Auditoria
- Log de todas as ações críticas
- Registro de avaliadores
- Histórico de mudanças de status
- Versionamento de propostas

### Performance
- Validação de tamanho de arquivos
- Otimização de uploads
- Cache de consultas frequentes
- Paginação de listas

---

## Contato e Suporte

Para mais informações sobre o ProjetoFlow, entre em contato com a equipe de desenvolvimento ou consulte a documentação técnica adicional no repositório.

---

**Versão do Documento**: 1.0  
**Data**: 2025  
**Status**: Em Desenvolvimento

Reuniões:

Semana 29/10/2025 a 02/11/2025: https://github.com/HeitorQueiroga49355/integrador-1/wiki/Hist%C3%B3rico-do-projeto

Semana 03/11/2025 a 10/11/2025: https://github.com/HeitorQueiroga49355/integrador-1/wiki/Hist%C3%B3rico-do-projeto-2

Semana 10/11/2025 a 16/11/2025: https://github.com/HeitorQueiroga49355/integrador-1/wiki/Hist%C3%B3rico-do-projeto-3

Semana 17/11/2025 a 23/11/2025: https://github.com/HeitorQueiroga49355/integrador-1/wiki/Hist%C3%B3rico-do-projeto-4

Semana 24/11/2025 a 30/11/2025: https://github.com/HeitorQueiroga49355/integrador-1/wiki/Hist%C3%B3rico-do-projeto-5

Semana 01/12/2025 a 07/12/2025: https://github.com/HeitorQueiroga49355/integrador-1/wiki/Hist%C3%B3rico-do-projeto-6

