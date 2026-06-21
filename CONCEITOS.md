# Conceitos Fundamentais - AWS Step Functions

## 📌 Índice
1. [O que é Step Functions?](#o-que-é-step-functions)
2. [Componentes Principais](#componentes-principais)
3. [Tipos de Estados](#tipos-de-estados)
4. [Amazon States Language](#amazon-states-language)
5. [Fluxos de Execução](#fluxos-de-execução)
6. [Tratamento de Erros](#tratamento-de-erros)

---

## O que é Step Functions?

**AWS Step Functions** é um serviço gerenciado que permite orquestrar workflows complexos usando máquinas de estado visuais. É ideal para:

- Coordenar múltiplos serviços AWS
- Criar workflows visuais sem código de orquestração
- Adicionar lógica de negócio complexa entre serviços
- Monitorar execução em tempo real

### Vantagens

| Aspecto | Benefício |
|--------|-----------|
| **Sem Servidor** | Sem gerenciar infraestrutura |
| **Escalabilidade** | Suporta bilhões de execuções |
| **Rastreabilidade** | Histórico completo de cada execução |
| **Integração Nativa** | Funciona nativamente com serviços AWS |
| **Custo** | Pay-per-use (pagamento por transição) |

---

## Componentes Principais

### 1. State Machine (Máquina de Estado)

Uma máquina de estado é definida em **Amazon States Language** (JSON) e descreve o fluxo lógico completo.

```json
{
  "Comment": "Uma simples state machine",
  "StartAt": "Estado1",
  "States": {
    "Estado1": { "Type": "Task", "End": true }
  }
}
```

**Campos obrigatórios:**
- `StartAt` - Nome do primeiro estado
- `States` - Dicionário de todos os estados

### 2. Estados (States)

Cada estado representa um passo no workflow. Existem 8 tipos principais.

### 3. Execução (Execution)

Uma instância de execução da state machine. Pode ser:
- **Disparada manualmente** via console ou API
- **Disparada por eventos** (S3, EventBridge, etc.)
- **Disparada por aplicações** (SDK)

### 4. Transições

Conexão entre estados. Podem ser:
- **Unconditional** - sempre vai para o próximo
- **Conditional** - depende de lógica Choice

---

## Tipos de Estados

### 1. Pass State
Passa dados adiante sem fazer nada. Útil para transformar dados.

```json
{
  "Type": "Pass",
  "Result": "Hello World",
  "ResultPath": "$.mensagem",
  "Next": "ProximoEstado"
}
```

### 2. Task State
Executa trabalho real (Lambda, DynamoDB, SNS, etc.).

```json
{
  "Type": "Task",
  "Resource": "arn:aws:lambda:us-east-1:123456789:function:MyFunction",
  "Next": "ProximoEstado",
  "Catch": [{
    "ErrorEquals": ["States.ALL"],
    "Next": "EstadoErro"
  }]
}
```

### 3. Choice State
Implementa lógica condicional (if/else).

```json
{
  "Type": "Choice",
  "Choices": [
    {
      "Variable": "$.idade",
      "NumericGreaterThan": 18,
      "Next": "Adulto"
    }
  ],
  "Default": "Menor"
}
```

### 4. Wait State
Pausa o workflow por tempo determinado.

```json
{
  "Type": "Wait",
  "Seconds": 300,
  "Next": "ProximoEstado"
}
```

Ou até uma timestamp:
```json
{
  "Type": "Wait",
  "Timestamp": "2025-01-01T00:00:00Z",
  "Next": "ProximoEstado"
}
```

### 5. Parallel State
Executa múltiplos branches em paralelo.

```json
{
  "Type": "Parallel",
  "Branches": [
    {
      "StartAt": "Branch1",
      "States": { "Branch1": { "Type": "Pass", "End": true } }
    },
    {
      "StartAt": "Branch2",
      "States": { "Branch2": { "Type": "Pass", "End": true } }
    }
  ],
  "Next": "ProximoEstado"
}
```

### 6. Map State
Itera sobre um array executando o mesmo workflow.

```json
{
  "Type": "Map",
  "ItemsPath": "$.items",
  "Iterator": {
    "StartAt": "ProcessarItem",
    "States": {
      "ProcessarItem": { "Type": "Pass", "End": true }
    }
  },
  "Next": "ProximoEstado"
}
```

### 7. Succeed State
Termina o workflow com sucesso.

```json
{
  "Type": "Succeed"
}
```

### 8. Fail State
Termina o workflow com falha.

```json
{
  "Type": "Fail",
  "Error": "CodigoErro",
  "Cause": "Descrição do erro"
}
```

---

## Amazon States Language

### Estrutura Básica

```json
{
  "Comment": "Descrição opcional",
  "StartAt": "NomePrimeiroEstado",
  "TimeoutSeconds": 3600,
  "States": {
    "NomePrimeiroEstado": {
      "Type": "Task|Pass|Choice|Wait|Parallel|Map|Succeed|Fail",
      "Comment": "Descrição do estado",
      "Next": "ProximoEstado"
    }
  }
}
```

### Variáveis e InputPath/OutputPath

- **InputPath** - Qual dado chega no estado (`$.` = tudo)
- **OutputPath** - Qual dado sai do estado
- **ResultPath** - Onde colocar o resultado

```json
{
  "Type": "Task",
  "Resource": "arn:...",
  "InputPath": "$.parametros",
  "ResultPath": "$.resultado",
  "OutputPath": "$",
  "Next": "Proximo"
}
```

---

## Fluxos de Execução

### Fluxo Sequencial Simples

```
Estado1 → Estado2 → Estado3 → Sucesso
```

### Fluxo com Decisão

```
Estado1 → Choice → Sim → Estado2 → Sucesso
          └→ Não → Estado3 → Sucesso
```

### Fluxo com Retry e Catch

```
Task (com erro)
├─ Retry 3x com backoff
└─ Se falhar → Catch → EstadoAlternativo → Sucesso
```

### Fluxo Paralelo

```
ParallelState
├─ Branch1 → Task1 → Fim
├─ Branch2 → Task2 → Fim
└─ Branch3 → Task3 → Fim
   (Todos em paralelo, convergem no próximo estado)
```

---

## Tratamento de Erros

### Try-Catch Pattern

```json
{
  "Type": "Task",
  "Resource": "arn:aws:lambda:...",
  "Catch": [
    {
      "ErrorEquals": ["States.TaskFailed"],
      "Next": "TratarErroSpecifico"
    },
    {
      "ErrorEquals": ["States.ALL"],
      "ResultPath": "$.erro",
      "Next": "TratarErroGenerico"
    }
  ],
  "End": true
}
```

### Retry Pattern

```json
{
  "Type": "Task",
  "Resource": "arn:...",
  "Retry": [
    {
      "ErrorEquals": ["States.TaskFailed"],
      "IntervalSeconds": 2,
      "MaxAttempts": 3,
      "BackoffRate": 2.0
    }
  ],
  "End": true
}
```

**BackoffRate de 2.0 significa:**
- 1ª tentativa: imediato
- 2ª tentativa: após 2 segundos
- 3ª tentativa: após 4 segundos (2 * 2)
- 4ª tentativa: após 8 segundos (4 * 2)

---

## Padrões Comuns

### Pattern 1: Processamento em Pipeline

```
Input → Validação → Processamento → Transformação → Output
```

### Pattern 2: Decisão e Branches

```
Input → Validação → Choice
├─ Se válido → Processar → Output
└─ Se inválido → Notificar erro → Output
```

### Pattern 3: Fan-Out / Fan-In

```
Input → Parallel (múltiplas tasks)
         ├─ Task1
         ├─ Task2
         └─ Task3
         → Agregar resultados → Output
```

### Pattern 4: Retry com Fallback

```
TaskPrincipal
├─ Retry 3x
└─ Se falhar → TaskAlternativa → Output
```

---

## Casos de Uso Reais

1. **Processamento de Pedidos**
   - Validar → Processar pagamento → Atualizar estoque → Notificar

2. **ETL de Dados**
   - Extrair → Transformar → Carregar → Validar

3. **Aprovações Multi-Passo**
   - Submeter → Aprovação L1 → Aprovação L2 → Processar

4. **Orquestração de Microsserviços**
   - Serviço A → Serviço B → Serviço C → Resultado

5. **Backup e Disaster Recovery**
   - Copiar dados → Validar → Notificar sucesso/erro

---

## Monitoramento

O Step Functions fornece visibilidade completa:

- **CloudWatch Logs** - Logs detalhados de cada execução
- **Executions History** - Histórico com timestamps
- **State Machine Visualization** - Diagrama visual do fluxo
- **Metrics** - Latência, sucesso/falha, custo

---

**Próximo:** Veja `IMPLEMENTACOES.md` para exemplos práticos!
