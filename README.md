# Projeto de Agente de IA para Atendimento e Agendamento via WhatsApp

## Visão Geral

Este repositório apresenta uma versão pública e sanitizada de um projeto de automação construído em `n8n` para atendimento conversacional e agendamento de serviços via WhatsApp.

O objetivo da solução é demonstrar uma arquitetura modular de workflows capaz de receber mensagens, interpretar intenções com apoio de IA, consultar disponibilidade, registrar dados operacionais e executar ações de agendamento em integrações externas.

## Objetivo do Projeto

O projeto foi estruturado para automatizar etapas centrais do atendimento digital, com foco em:

- recepção de mensagens via WhatsApp;
- condução de atendimento automatizado;
- identificação de intenção de agendamento, reagendamento e cancelamento;
- consulta de profissionais e horários;
- integração com agenda e base de dados;
- apoio operacional com uso de IA.

## Arquitetura em 4 Fluxos

Os workflows foram organizados na pasta [`workflows`](./workflows) para evidenciar a separação de responsabilidades da solução.

### 1. Entrada e Tratamento de Mensagens

Arquivo: [`workflows/01-whatsapp-webhook-mensagens.json`](./workflows/01-whatsapp-webhook-mensagens.json)

Responsável por receber eventos do WhatsApp, validar mensagens relevantes, extrair dados úteis da entrada e preparar o conteúdo para o fluxo conversacional.

### 2. Agente Principal de Atendimento

Arquivo: [`workflows/02-agente-principal-atendimento.json`](./workflows/02-agente-principal-atendimento.json)

Representa a camada principal de atendimento com IA. Este fluxo mantém o contexto da conversa, interpreta a intenção do usuário e decide quando acionar recursos externos.

### 3. Orquestração de Ferramentas

Arquivo: [`workflows/03-mcp-server-orquestrador.json`](./workflows/03-mcp-server-orquestrador.json)

Faz a ponte entre o agente e as operações disponíveis, organizando o acesso às ferramentas e reduzindo o acoplamento entre a lógica conversacional e a execução operacional.

### 4. Execução das Operações

Arquivo: [`workflows/04-mcp-tools-operacoes.json`](./workflows/04-mcp-tools-operacoes.json)

Concentra as ações práticas do processo, como consultas, integração com agenda e manipulação dos dados necessários para o atendimento e o agendamento.

## Funcionalidades

- atendimento automatizado via WhatsApp;
- triagem inicial da demanda do cliente;
- interpretação conversacional com IA;
- consulta de profissionais;
- verificação de disponibilidade;
- criação e atualização de registros de atendimento;
- agendamento, reagendamento e cancelamento;
- manutenção de contexto ao longo da conversa;
- integração entre canal de atendimento, agenda e base de dados.

## Stack Utilizada

- `n8n`
- `Docker`
- `Evolution API`
- `Google Calendar`
- `Supabase`
- `IA` aplicada ao atendimento conversacional

## Estrutura da Versão Pública

```text
.
|-- .env.example
|-- .gitignore
|-- README.md
`-- workflows/
    |-- 01-whatsapp-webhook-mensagens.json
    |-- 02-agente-principal-atendimento.json
    |-- 03-mcp-server-orquestrador.json
    `-- 04-mcp-tools-operacoes.json
```

## Observação Importante

Este repositório é uma versão pública sanitizada para portfólio e publicação no GitHub.

Credenciais, tokens, chaves de API, identificadores internos, dados de teste sensíveis, nomes comerciais específicos e referências operacionais privadas foram removidos ou substituídos por placeholders.
