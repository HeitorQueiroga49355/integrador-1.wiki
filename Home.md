# ProjetoFlow - Documentação do Sistema

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Objetivo do Sistema](#objetivo-do-sistema)
- [Atores do Sistema](#atores-do-sistema)
- [Funcionalidades Principais](#funcionalidades-principais)
- [Casos de Uso](#casos-de-uso)
- [Tecnologias](#tecnologias)
- [Requisitos](#requisitos)

---

## 🎯 Visão Geral

**ProjetoFlow** é uma plataforma web para gerenciamento de propostas de projetos de pesquisa e inovação em instituições de ensino e pesquisa. O sistema facilita todo o processo de submissão, avaliação e acompanhamento de projetos acadêmicos.

### Descrição do Produto

O sistema oferece uma solução completa para gerenciar o portfólio de projetos através de:

- **Submissão de propostas** com formulários padronizados
- **Designação de avaliadores** para análise de projetos
- **Acompanhamento de status** em tempo real
- **Gestão de editais** pela instituição
- **Avaliação estruturada** com critérios definidos

---

## 🎯 Objetivo do Sistema

Coletar, analisar e definir as necessidades de gerenciamento de propostas de projetos de pesquisa e inovação, fornecendo:

- Ambiente centralizado para submissão de propostas
- Processo transparente de avaliação
- Acompanhamento do ciclo de vida dos projetos
- Gestão eficiente de editais e prazos
- Comunicação automatizada entre pesquisadores e instituição

---

## 👥 Atores do Sistema

### 1. Pesquisador

**Descrição:** Usuário que submete propostas de projetos de pesquisa e inovação.

**Responsabilidades:**
- Realizar cadastro no sistema
- Submeter propostas de projetos
- Editar propostas antes do fechamento do edital
- Acompanhar status das submissões
- Visualizar editais disponíveis

**Insumos ao sistema:**
- Cadastro como usuário pesquisador
- Dados do projeto (título, resumo, objetivos, metodologia, cronograma, orçamento)
- Documentos obrigatórios (projeto completo, currículo, anexos)

### 2. Instituição

**Descrição:** Representante institucional responsável pela gestão dos editais e avaliação das propostas.

**Responsabilidades:**
- Gerenciar editais (criar, editar, publicar, encerrar)
- Avaliar propostas submetidas
- Atualizar status das submissões
- Gerenciar colaboradores
- Direcionar submissões para avaliadores

**Insumos ao sistema:**
- Cadastro como instituição
- Dados dos editais
- Critérios de avaliação
- Pareceres e notas

---

## 🚀 Funcionalidades Principais

### Para Pesquisadores

1. **Cadastro e Autenticação**
   - Registro com dados pessoais e acadêmicos
   - Login seguro com email e senha
   - Recuperação de senha

2. **Gestão de Propostas**
   - Criar novas propostas vinculadas a editais
   - Editar propostas em elaboração
   - Atualizar propostas submetidas (antes do encerramento)
   - Anexar documentos obrigatórios
   - Salvar rascunhos
   - Visualizar histórico de versões

3. **Acompanhamento**
   - Visualizar status das submissões em tempo real
   - Acessar pareceres de avaliação
   - Baixar comprovantes de submissão
   - Receber notificações por email

### Para Instituição

1. **Gestão de Editais**
   - Criar e configurar novos editais
   - Editar editais existentes
   - Publicar editais para pesquisadores
   - Encerrar editais
   - Definir campos personalizados para formulários

2. **Avaliação de Propostas**
   - Visualizar todas as submissões
   - Filtrar por edital, status, área de conhecimento
   - Avaliar propostas com critérios estruturados
   - Atribuir notas e emitir pareceres
   - Aprovar, rejeitar ou solicitar complementação
   - Acompanhar prazos de avaliação

3. **Comunicação**
   - Notificar pesquisadores automaticamente
   - Enviar solicitações de complementação
   - Comunicar resultados de avaliações

---

## 📊 Casos de Uso

### Diagrama de Casos de Uso

```
┌─────────────────────────────────────────────────────────────┐
│                                                               │
│  Pesquisador                    ProjetoFlow                   │
│      │                                                        │
│      ├──> UC01: Realizar Cadastro                            │
│      ├──> UC02: Fazer Login                                  │
│      └──> UC04: Submeter Projeto                             │
│               ├─ Criar Nova Proposta                         │
│               ├─ Editar Proposta                             │
│               ├─ Visualizar Status                           │
│               └─ Excluir Proposta                            │
│                                                               │
│  Instituição                                                  │
│      │                                                        │
│      ├──> UC02: Fazer Login                                  │
│      ├──> UC03: Lançar Edital                                │
│      │       ├─ Criar Novo Edital                            │
│      │       ├─ Editar Edital                                │
│      │       ├─ Encerrar Edital                              │
│      │       └─ Excluir Edital                               │
│      └──> UC05: Avaliar Submissões                           │
│              ├─ Avaliar Proposta                             │
│              ├─ Solicitar Complementação                     │
│              └─ Visualizar Histórico                         │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 UC01 - Realizar Cadastro

**Ator Principal:** Pesquisador não cadastrado

**Pré-condições:**
- O pesquisador não possui cadastro no sistema
- O sistema está disponível e acessível

**Pós-condições:**
- Novo pesquisador cadastrado no sistema
- Usuário pode realizar login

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
   - Senha (mínimo 8 caracteres)
   - Confirmação de senha
4. Pesquisador preenche todos os campos obrigatórios
5. Pesquisador aceita os termos de uso e política de privacidade (LGPD)
6. Sistema valida os dados inseridos
7. Sistema verifica se email/CPF não estão cadastrados
8. Sistema criptografa a senha
9. Sistema registra o novo usuário no banco de dados
10. Sistema exibe mensagem de sucesso e redireciona para login

### Fluxos Alternativos

**FA01 - Dados inválidos**
- Sistema exibe mensagem de erro específica para cada campo
- Sistema mantém os dados já preenchidos
- Pesquisador corrige os dados

**FA02 - Email já cadastrado**
- Sistema exibe mensagem "Email já cadastrado no sistema"
- Sistema oferece opção de recuperar senha

**FA03 - Senhas não conferem**
- Sistema exibe mensagem "As senhas não conferem"
- Pesquisador corrige as senhas

**FA04 - CPF já cadastrado**
- Sistema exibe mensagem "CPF já cadastrado no sistema"
- Sistema oferece opção de recuperar acesso

### Requisitos Especiais

- Senha deve ter no mínimo 8 caracteres, incluindo letras, números e caracteres especiais
- CPF deve ser validado através de algoritmo de verificação
- Todos os dados pessoais devem ser tratados conforme LGPD
- Interface deve ser responsiva

---

## 🔐 UC02 - Fazer Login

**Ator Principal:** Usuário cadastrado

**Pré-condições:**
- Usuário possui cadastro ativo no sistema
- Sistema está disponível

**Pós-condições:**
- Usuário autenticado no sistema
- Sessão de usuário criada
- Acesso concedido conforme perfil

### Fluxo Principal

1. Usuário acessa a página de login do sistema
2. Sistema exibe formulário de login
3. Usuário preenche email e senha
4. Sistema valida as credenciais
5. Sistema cria sessão para o usuário
6. Sistema redireciona para dashboard conforme perfil:
   - **Pesquisador:** Dashboard com submissões e editais disponíveis
   - **Instituição:** Dashboard com submissões para avaliar e gestão de editais

### Fluxos de Exceção

**FE01 - Conta bloqueada por tentativas**
- Após 5 tentativas inválidas, sistema bloqueia conta por 30 minutos
- Sistema envia email notificando o bloqueio

**FE02 - Conta inativa**
- Sistema exibe mensagem "Conta inativa. Entre em contato com o suporte"

**FE03 - Sessão expirada**
- Sistema salva estado atual (se possível)
- Sistema redireciona para login com mensagem

---

## 📢 UC03 - Lançar Edital

**Ator Principal:** Instituição

**Pré-condições:**
- Usuário autenticado como Instituição
- Usuário possui permissão para gerenciar editais

**Pós-condições:**
- Edital criado/atualizado no sistema
- Pesquisadores notificados (se publicado)
- Edital disponível para submissões (se publicado)

### Fluxo Principal - Criar Novo Edital

1. Instituição acessa menu "Editais"
2. Instituição clica em "Novo Edital"
3. Sistema apresenta formulário com campos:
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
4. Instituição preenche os campos obrigatórios
5. Instituição anexa documento completo do edital (PDF)
6. Instituição define configurações de formulário de submissão
7. Instituição clica em "Salvar como Rascunho" ou "Publicar"
8. Sistema valida todos os campos obrigatórios
9. Sistema verifica se não há conflito de datas
10. Sistema salva o edital no banco de dados
11. Se status = "Publicado":
    - Sistema envia notificação por email para todos os pesquisadores
    - Sistema exibe edital na lista de editais ativos

### Fluxos Alternativos

**FA01 - Editar edital**
- Instituição seleciona edital existente e clica em "Editar"
- Sistema carrega dados do edital
- Instituição modifica campos desejados
- Se edital já possui submissões, sistema exibe aviso sobre impacto

**FA02 - Encerrar edital**
- Instituição seleciona edital ativo e clica em "Encerrar"
- Sistema altera status para "Encerrado"
- Sistema bloqueia novas submissões
- Sistema bloqueia edição de submissões existentes
- Sistema notifica pesquisadores

**FA03 - Excluir edital**
- Sistema verifica se edital possui submissões
- Se possui submissões: não permite exclusão
- Se não possui: confirma e remove edital

### Requisitos Especiais

- Sistema deve validar datas automaticamente
- Alertas devem ser enviados quando prazos estiverem próximos
- Edital encerrado não pode ser reaberto sem perder submissões
- Todas as ações devem ser registradas em log de auditoria

---

## 📄 UC04 - Submeter Projeto

**Ator Principal:** Pesquisador

**Pré-condições:**
- Pesquisador autenticado no sistema
- Existe pelo menos um edital publicado e aberto
- Edital não está encerrado

**Pós-condições:**
- Proposta criada/atualizada no sistema
- Status da proposta registrado
- Instituição notificada (se proposta foi submetida)
- Arquivos anexados armazenados

### Fluxo Principal - Criar Nova Proposta

1. Pesquisador acessa menu "Minhas Propostas"
2. Sistema exibe lista de propostas do pesquisador com seus status
3. Pesquisador clica em "Nova Proposta"
4. Sistema exibe lista de editais abertos
5. Pesquisador seleciona edital desejado
6. Sistema carrega formulário configurado para o edital
7. Sistema apresenta formulário com campos:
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
   - Equipe do projeto (coordenador e colaboradores)
   - Campos personalizados (conforme edital)
8. Pesquisador preenche os campos do formulário
9. Pesquisador anexa documentos obrigatórios:
   - Projeto completo (PDF)
   - Currículo do coordenador
   - Outros documentos conforme edital
10. Pesquisador clica em "Salvar Rascunho" ou "Submeter Proposta"
11. Sistema valida todos os campos obrigatórios
12. Sistema valida tamanho e formato dos arquivos (máx. 50MB)
13. **Se "Salvar Rascunho":**
    - Sistema salva proposta com status "Em elaboração"
14. **Se "Submeter Proposta":**
    - Sistema solicita confirmação
    - Sistema altera status para "Submetida"
    - Sistema registra data/hora da submissão
    - Sistema gera protocolo único de submissão
    - Sistema envia email de confirmação ao pesquisador
    - Sistema notifica instituição sobre nova submissão
    - Sistema exibe mensagem com número de protocolo

### Fluxos Alternativos

**FA01 - Editar proposta em elaboração**
- Pesquisador seleciona proposta com status "Em elaboração"
- Sistema verifica se edital ainda está aberto
- Pesquisador modifica campos desejados
- Pesquisador pode adicionar/remover anexos

**FA02 - Editar proposta submetida (antes do encerramento)**
- Sistema verifica se edital ainda está aberto
- Se edital encerrou: sistema permite apenas visualização
- Se edital aberto:
  - Sistema cria nova versão da proposta
  - Sistema mantém histórico de versões anteriores
  - Sistema atualiza data/hora da última submissão
  - Sistema notifica instituição sobre atualização

**FA03 - Visualizar detalhes e status**
- Sistema exibe todos os detalhes da proposta
- Sistema exibe status atual:
  - Em elaboração
  - Submetida
  - Em avaliação
  - Aprovada
  - Rejeitada
- Sistema exibe histórico de mudanças de status
- Sistema exibe protocolo e comentários da avaliação
- Pesquisador pode baixar comprovante de submissão

**FA04 - Excluir proposta**
- Apenas propostas "Em elaboração" podem ser excluídas
- Sistema solicita confirmação
- Sistema remove proposta e arquivos anexados
- Sistema registra ação em log de auditoria

### Fluxos de Exceção

**FE01 - Campos obrigatórios não preenchidos**
- Sistema exibe mensagem indicando campos vazios
- Sistema destaca campos em vermelho

**FE02 - Arquivo muito grande**
- Sistema exibe mensagem sobre tamanho máximo (50MB)
- Sistema solicita novo arquivo

**FE03 - Formato de arquivo inválido**
- Sistema lista formatos aceitos: PDF, DOC, DOCX, XLS, XLSX
- Sistema solicita novo arquivo

**FE04 - Edital encerrado durante submissão**
- Sistema exibe mensagem sobre encerramento
- Sistema oferece opção de salvar como rascunho

**FE05 - Proposta duplicada**
- Sistema exibe mensagem sobre proposta existente
- Sistema oferece opção de visualizar proposta

---

## ✅ UC05 - Avaliar Submissões

**Ator Principal:** Instituição

**Pré-condições:**
- Usuário autenticado como Instituição
- Existem propostas submetidas para avaliação
- Proposta possui status "Submetida" ou "Em avaliação"

**Pós-condições:**
- Avaliação registrada no sistema
- Status da proposta atualizado
- Pesquisador notificado sobre resultado
- Log de auditoria atualizado

### Fluxo Principal - Avaliar Proposta

1. Instituição acessa menu "Avaliar Submissões"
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
4. Instituição seleciona proposta para avaliar
5. Sistema altera status da proposta para "Em avaliação"
6. Sistema exibe interface de avaliação com dados completos e arquivos
7. Instituição preenche formulário de avaliação:
   - **Critérios de avaliação (notas 0-10):**
     - Relevância científica
     - Viabilidade metodológica
     - Adequação do orçamento
     - Qualificação da equipe
     - Impacto esperado
   - **Nota final** (calculada automaticamente ou manual)
   - **Parecer detalhado** (texto livre, obrigatório)
   - **Pontos fortes** (texto livre)
   - **Pontos fracos** (texto livre)
   - **Recomendações** (texto livre, opcional)
   - **Decisão final:**
     - Aprovar
     - Rejeitar
     - Solicitar complementação
8. Sistema valida preenchimento de campos obrigatórios
9. Instituição clica em "Salvar Avaliação"
10. Sistema atualiza status da proposta conforme decisão:
    - Se "Aprovar": status = "Aprovada"
    - Se "Rejeitar": status = "Rejeitada"
    - Se "Solicitar complementação": status = "Em complementação"
11. Sistema registra data/hora da avaliação
12. Sistema registra avaliador em log de auditoria
13. Sistema envia notificação por email ao pesquisador com:
    - Decisão da avaliação
    - Parecer
    - Próximos passos

### Fluxos Alternativos

**FA01 - Salvar rascunho de avaliação**
- Sistema salva avaliação parcial
- Sistema mantém status "Em avaliação"
- Sistema NÃO notifica pesquisador
- Instituição pode retornar depois para completar

**FA02 - Requisitar informações adicionais**
- Instituição seleciona "Solicitar complementação"
- Instituição define prazo para complementação
- Sistema altera status para "Em complementação"
- Sistema notifica pesquisador com solicitações específicas
- Após complementação, proposta retorna para status "Submetida"

**FA03 - Consultar avaliações anteriores**
- Sistema exibe todas as versões da proposta
- Sistema exibe avaliações parciais salvas
- Sistema exibe histórico de mudanças de status
- Instituição pode comparar versões

**FA04 - Aplicar filtros à lista**
- Sistema atualiza lista conforme critérios
- Sistema exibe contagem de resultados
- Sistema permite exportar lista filtrada
- Sistema permite ordenar por diferentes campos

### Fluxos de Exceção

**FE01 - Campos obrigatórios não preenchidos**
- Sistema exibe mensagem sobre campos vazios
- Sistema destaca campos

**FE02 - Notas fora do intervalo**
- Sistema exibe mensagem "Nota deve estar entre 0 e 10"
- Sistema destaca campo com erro

**FE03 - Proposta já avaliada**
- Sistema exibe aviso e mostra avaliação existente
- Sistema permite visualização mas não edição

**FE04 - Prazo de avaliação vencido**
- Sistema destaca propostas com prazo vencido
- Sistema envia alerta automático para instituição
- Avaliação ainda pode ser realizada

---

## 💻 Tecnologias

### Backend
- **Framework:** Django
- **Linguagem:** Python
- **Banco de Dados:** PostgreSQL

### Características Técnicas

- Sistema web responsivo
- Autenticação segura com criptografia de senha
- Controle de sessão e bloqueio de conta
- Sistema de notificações por email
- Upload de arquivos com validação
- Logs de auditoria
- Conformidade com LGPD

---

## 📋 Requisitos

### Requisitos Funcionais (RF)

- **RF001:** Sistema deve permitir cadastro de pesquisadores
- **RF002:** Sistema deve permitir configuração de formulários personalizados por edital
- **RF003:** Sistema deve permitir submissão de propostas de projetos
- **RF004:** Sistema deve bloquear edição após encerramento do edital
- **RF005:** Sistema deve permitir acompanhamento de status das submissões
- **RF006:** Sistema deve permitir avaliação de propostas pela instituição
- **RF007:** Sistema deve registrar pareceres e notas de avaliação
- **RF009:** Sistema deve permitir comunicação entre instituição e pesquisador
- **RF010:** Sistema deve manter histórico de versões das propostas
- **RF011:** Sistema deve autenticar usuários
- **RF012:** Sistema deve enviar notificações por email
- **RF014:** Sistema deve manter log de auditoria de todas as ações

### Requisitos Não Funcionais (RNF)

- **RNF002:** Arquivos anexados devem ter tamanho máximo de 50MB
- **RNF008:** Sistema deve garantir segurança na autenticação
- **RNF009:** Sistema deve validar datas e enviar alertas de prazos
- **RNF010:** Sistema deve estar em conformidade com LGPD
- **RNF013:** Interface deve ser responsiva

---

## 📞 Responsáveis

### Instituto Federal do Rio Grande do Norte
- **Reitor:** José Arnóbio de Araújo Filho
- **Coordenador Geral:** Emanuel

### TH Software House
- **Presidentes:** Heitor Queiroga e Tallys Cesar

---

## 📝 Histórico de Versões

| Data | Versão | Descrição | Autor |
|------|--------|-----------|-------|
| 24/09/2025 | 1.0 | Versão inicial | Heitor Queiroga e Tallys Cesar |
| 27/10/2025 | 1.1 | Atualização | Heitor Queiroga e Tallys Cesar |

---

## 📄 Definições e Acrônimos

- **CRUD:** Create, Read, Update, Delete (Criar, Ler, Atualizar, Deletar)
- **RF:** Requisito Funcional
- **RNF:** Requisito Não Funcional
- **LGPD:** Lei Geral de Proteção de Dados
- **UC:** Use Case (Caso de Uso)
- **FA:** Fluxo Alternativo
- **FE:** Fluxo de Exceção

---

## 🔒 Segurança e Privacidade

O sistema ProjetoFlow está em conformidade com a **Lei Geral de Proteção de Dados (LGPD)**, implementando:

- Criptografia de senhas
- Controle de acesso baseado em perfis
- Bloqueio automático após tentativas falhas
- Registro de auditoria de todas as ações
- Proteção de dados pessoais dos pesquisadores
- Consentimento explícito nos termos de uso

---

Reuniões:

Semana 29/10/2025 a 02/11/2025: https://github.com/HeitorQueiroga49355/integrador-1/wiki/Hist%C3%B3rico-do-projeto

Semana 03/11/2025 a 10/11/2025: https://github.com/HeitorQueiroga49355/integrador-1/wiki/Hist%C3%B3rico-do-projeto-2

Semana 10/11/2025 a 16/11/2025: https://github.com/HeitorQueiroga49355/integrador-1/wiki/Hist%C3%B3rico-do-projeto-3

Semana 17/11/2025 a 23/11/2025: https://github.com/HeitorQueiroga49355/integrador-1/wiki/Hist%C3%B3rico-do-projeto-4

Semana 24/11/2025 a 30/11/2025: https://github.com/HeitorQueiroga49355/integrador-1/wiki/Hist%C3%B3rico-do-projeto-5

Semana 01/12/2025 a 07/12/2025: https://github.com/HeitorQueiroga49355/integrador-1/wiki/Hist%C3%B3rico-do-projeto-6

