# 🤖 Assistente de Suporte de TI

> **Projeto de automação de Service Desk desenvolvido e testado de ponta a ponta com Microsoft Teams, Copilot Studio, Power Automate e Microsoft Lists.**

O projeto permite que colaboradores abram chamados de suporte técnico por meio de uma conversa com um agente, enquanto o Power Automate processa as informações e registra automaticamente o chamado no Microsoft Lists.

**Status:** ✅ MVP funcional  
**Versão:** 1.0

---

## 🎯 Objetivo

Construir uma solução de Service Desk integrada ao Microsoft 365 capaz de:

- 🤖 Receber solicitações através de um agente conversacional;
- 📝 Coletar os dados necessários para abertura do chamado;
- ⚙️ Automatizar o processamento das informações;
- 📋 Registrar o chamado no Microsoft Lists;
- 🚦 Trabalhar com impacto, urgência, prioridade e status;
- 🔄 Servir de base para futuras automações de SLA, notificações e acompanhamento.

---

# 🏗️ Arquitetura

```text
┌─────────────────────────┐
│ 👤 Usuário              │
│ Microsoft Teams         │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ 🤖 Copilot Studio       │
│ Coleta as informações   │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ ⚙️ Power Automate       │
│ Processa os dados       │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ 📋 Microsoft Lists      │
│ IT_Chamados             │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ 🎫 Chamado registrado   │
│ + confirmação           │
└─────────────────────────┘
```

**Fluxo:** Usuário → Teams → Copilot Studio → Power Automate → Microsoft Lists → confirmação.

---

# 🧩 Tecnologias

| Tecnologia | Função |
|---|---|
| **Microsoft Teams** | Interface de interação |
| **Copilot Studio** | Agente conversacional |
| **Power Automate** | Automação e integração |
| **Microsoft Lists** | Registro dos chamados |
| **SharePoint** | Conector utilizado pelo fluxo |
| **Microsoft 365** | Ambiente de serviços |

---

# 🤖 Fluxo conversacional

O agente coleta:

1. Nome;
2. E-mail;
3. Categoria;
4. Descrição do problema;
5. Impacto;
6. Urgência;
7. Localização.

Antes de criar o chamado, o bot apresenta um resumo para confirmação:

```text
Confira as informações do chamado:

👤 Nome
📧 E-mail
📂 Categoria
📝 Problema
🚨 Impacto
⚡ Urgência
📍 Localização

Essas informações estão corretas?

✅ Sim, criar chamado
✏️ Não, quero corrigir
```

---

# 📋 Microsoft Lists

A lista utilizada é:

```text
IT_Chamados
```

Principais campos:

| Campo | Finalidade |
|---|---|
| ID | Identificador interno |
| Número do chamado | Protocolo |
| Usuário | Solicitante |
| E-mail | Contato |
| Departamento | Área |
| Localização | Local do problema |
| Categoria | Classificação |
| Subcategoria | Classificação detalhada |
| Descrição | Problema relatado |
| Impacto | Alcance do incidente |
| Urgência | Necessidade de atendimento |
| Prioridade | Criticidade |
| Status | Situação atual |
| Equipamento | Equipamento afetado |
| Patrimônio | Identificação do equipamento |
| Técnico responsável | Responsável |
| Solução | Procedimento realizado |
| Data de resolução | Encerramento |
| Avaliação | Satisfação |

---

# 🚦 Status

```text
Aberto
  ↓
Em triagem
  ↓
Em atendimento
  ├── Aguardando usuário ──┐
  └── Aguardando terceiro ─┤
                           ↓
                    Em atendimento
                           ↓
                       Resolvido
                           ↓
                        Fechado
```

Também pode existir **Reaberto** quando o problema continuar após a resolução.

---

# 🚦 Impacto, urgência e prioridade

### Impacto

```text
Individual
Equipe
Departamento
Empresa
```

### Urgência

```text
Baixa
Média
Alta
Crítica
```

### Prioridade

A evolução planejada é calcular automaticamente:

```text
Impacto + Urgência
        ↓
Power Automate
        ↓
Prioridade
```

---

# ⚙️ Power Automate

O fluxo inicial implementado possui a lógica:

```text
Disparar um fluxo
      ↓
Compor
      ↓
Criar item
      ↓
Compor
      ↓
Atualizar item
```

Na integração com o Copilot Studio:

```text
Quando um agente chama o fluxo
      ↓
Receber dados
      ↓
Criar item no Microsoft Lists
      ↓
Processar dados
      ↓
Atualizar item
      ↓
Responder ao agente
```

### Dados recebidos

```text
NomeUsuario
EmailUsuario
Categoria
Descricao
Impacto
Urgencia
Localizacao
```

### Mapeamento

```text
NomeUsuario  → Usuário
EmailUsuario → E-mail
Categoria    → Categoria
Descricao    → Descrição
Impacto      → Impacto
Urgencia     → Urgência
Localizacao  → Localização
```

---

# 📸 Documentação visual

As imagens abaixo são evidências reais do desenvolvimento e dos testes do projeto.

## 1. ⚙️ Power Automate — Fluxo de criação

O fluxo prepara os dados, cria o item no Microsoft Lists e atualiza as informações necessárias.

![Power Automate - Fluxo de criação do chamado](images/01-power-automate-criar-chamado.png)

**Resultado:** execução realizada com sucesso.

---

## 2. 🤖 Copilot Studio — Teste do agente

O agente realiza a conversa, coleta as informações e confirma o registro do chamado.

![Copilot Studio - Teste do agente](images/02-copilot-studio-teste.png)

**Resultado:** o agente concluiu a conversa e confirmou o registro.

---

## 3. 📋 Microsoft Lists — Chamado registrado

O chamado criado pelo fluxo é armazenado automaticamente na lista `IT_Chamados`.

![Microsoft Lists - Chamados](images/03-microsoft-lists.png)

**Resultado:** dados do chamado registrados no Lists.

---

# 🔄 Integração ponta a ponta

```text
👤 Usuário
    ↓
Microsoft Teams
    ↓
🤖 Copilot Studio
    ↓
⚙️ Power Automate
    ↓
📋 Microsoft Lists
    ↓
🎫 Chamado registrado
    ↓
🤖 Confirmação ao usuário
```

### Evidência do teste

```text
✅ Usuário inicia a solicitação
↓
✅ Copilot coleta os dados
↓
✅ Usuário confirma
↓
✅ Power Automate é acionado
↓
✅ Item é criado no Lists
↓
✅ Dados são armazenados
↓
✅ Copilot confirma o registro
```

---

# 🧪 Testes e troubleshooting

Durante os primeiros testes ocorreu um erro relacionado à identificação do usuário:

```text
The user specified was not found
```

O problema estava relacionado à utilização de um campo do SharePoint do tipo **Pessoa ou Grupo**, que dependia da resolução da identidade no diretório.

### Solução

Para o solicitante, foram utilizados campos de texto:

```text
Nome
E-mail
```

Isso simplificou o MVP e permitiu o registro das informações sem depender da resolução do usuário.

Para futuras versões, **Pessoa ou Grupo** pode ser utilizado para atribuir chamados aos técnicos.

---

# 🎫 Protocolo

Uma melhoria planejada é apresentar ao usuário um protocolo amigável:

```text
INC-2026-00001
INC-2026-00002
INC-2026-00003
```

---

# 🚀 Roadmap

## Versão 1.0 — MVP

- [x] Microsoft Lists
- [x] Estrutura de chamados
- [x] Status
- [x] Impacto
- [x] Urgência
- [x] Power Automate
- [x] Criação automática
- [x] Copilot Studio
- [x] Integração com o fluxo
- [x] Teste no agente
- [x] Registro no Lists

## Versão 1.1

- [ ] Protocolo automático
- [ ] Notificação para equipe de TI
- [ ] Notificação ao solicitante
- [ ] Atribuição de técnico
- [ ] Prioridade automática
- [ ] Atualização de status

## Versão 1.2

- [ ] Consulta de chamados
- [ ] Meus chamados
- [ ] Reabertura
- [ ] Histórico
- [ ] Pesquisa de satisfação

## Versão 2.0

- [ ] SLA
- [ ] Escalonamento automático
- [ ] Dashboard
- [ ] Indicadores
- [ ] Base de conhecimento
- [ ] Sugestão de solução com IA
- [ ] Categorização automática
- [ ] Priorização automática

---

# 📊 Indicadores futuros

- Quantidade de chamados;
- Chamados por categoria;
- Chamados por prioridade;
- Tempo médio de atendimento;
- Tempo médio de resolução;
- Cumprimento de SLA;
- Chamados reabertos;
- Chamados por técnico;
- Chamados por departamento;
- Principais problemas recorrentes;
- Satisfação dos usuários.

---

# 🔐 Segurança e privacidade

Não devem ser publicados no repositório:

- ❌ Senhas;
- ❌ Tokens;
- ❌ Client Secrets;
- ❌ Connection IDs;
- ❌ Credenciais;
- ❌ URLs internas;
- ❌ Dados confidenciais;
- ❌ Exportações reais contendo dados de usuários.

Para uma versão pública, recomenda-se utilizar dados fictícios nos exemplos e revisar os prints antes da publicação.

---

# 📚 Aprendizados

O projeto proporcionou experiência prática em:

- Automação de processos;
- Power Automate;
- Copilot Studio;
- Microsoft Teams;
- Microsoft Lists;
- Integração entre serviços Microsoft 365;
- Modelagem de dados para Service Desk;
- Workflows;
- Tratamento de erros;
- Testes de integração;
- Arquitetura de soluções.

---

# 🎯 Resultado

O MVP demonstra uma solução funcional em que:

```text
Usuário
   ↓
Teams / Copilot
   ↓
Coleta de informações
   ↓
Power Automate
   ↓
Microsoft Lists
   ↓
Chamado registrado
   ↓
Confirmação ao usuário
```

O projeto foi construído de forma incremental, começando pela estrutura dos chamados e evoluindo até a integração conversacional com o agente.

A arquitetura permite adicionar posteriormente **SLA, notificações, dashboards, base de conhecimento, IA, categorização automática e integração com plataformas de ITSM**.

---

## 👨‍💻 Projeto de portfólio

**Service Desk • ITSM • Microsoft 365 • Automação • Low-code • Copilot Studio • Power Automate • Microsoft Lists • Microsoft Teams**
