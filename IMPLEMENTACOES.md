# Guia Prático de Implementação - AWS Step Functions

## 📌 Índice
1. [Setup Inicial](#setup-inicial)
2. [Primeira State Machine](#primeira-state-machine)
3. [Integração com Lambda](#integração-com-lambda)
4. [Tratamento de Erros](#tratamento-de-erros-prático)
5. [Padrões Avançados](#padrões-avançados)
6. [Testes e Debug](#testes-e-debug)

---

## Setup Inicial

### Pré-requisitos

✅ Conta AWS ativa  
✅ Acesso ao console AWS  
✅ Permissões IAM para Step Functions e Lambda  
✅ (Opcional) AWS CLI instalado  

### Role IAM Necessária

Step Functions precisa de uma role com permissões para serviços que vai chamar:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "lambda:InvokeFunction",
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "sns:Publish",
        "sqs:SendMessage"
      ],
      "Resource": "*"
    }
  ]
}
```

---

## Primeira State Machine

### Passo 1: Criar no Console

1. Abrir AWS Console → Step Functions
2. Clique em "Create state machine"
3. Escolha "Edit as code"
4. Cole o JSON da state machine

### Passo 2: State Machine Hello World

```json
{
  "Comment": "Minha primeira state machine",
  "StartAt": "Saudacao",
  "States": {
    "Saudacao": {
      "Type": "Pass",
      "Result": "Olá, Step Functions!",
      "ResultPath": "$.mensagem",
      "Next": "MostrarMensagem"
    },
    "MostrarMensagem": {
      "Type": "Pass",
      "End": true
    }
  }
}
```

### Passo 3: Testar Execução

1. Clique em "Create"
2. Clique em "Start execution"
3. Input (pode deixar `{}`)
4. Veja o resultado na aba "Executions"

**Output esperado:**
```json
{
  "mensagem": "Olá, Step Functions!"
}
```

---

## Integração com Lambda

### Passo 1: Criar Função Lambda

```python
# lambda_function.py
import json

def lambda_handler(event, context):
    """
    Função simples que processa dados
    """
    nome = event.get('nome', 'Visitante')
    
    resultado = {
        'statusCode': 200,
        'mensagem': f'Olá, {nome}!',
        'processado': True
    }
    
    return resultado
```

### Passo 2: Obter ARN da Lambda

1. Console Lambda
2. Copie o ARN completo: `arn:aws:lambda:REGION:ACCOUNT:function:NOME`

### Passo 3: State Machine com Lambda

```json
{
  "Comment": "Invocar Lambda e processar resultado",
  "StartAt": "PrepararInput",
  "States": {
    "PrepararInput": {
      "Type": "Pass",
      "Parameters": {
        "nome.$": "$.nome"
      },
      "Next": "InvocarLambda"
    },
    "InvocarLambda": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123456789012:function:MeuaPrimeiraLambda",
      "Next": "ProcessarResultado"
    },
    "ProcessarResultado": {
      "Type": "Pass",
      "ResultPath": "$.lambdaResult",
      "Next": "Sucesso"
    },
    "Sucesso": {
      "Type": "Succeed"
    }
  }
}
```

### Passo 4: Testar

Input:
```json
{
  "nome": "Thiago"
}
```

Resultado:
```json
{
  "nome": "Thiago",
  "lambdaResult": {
    "statusCode": 200,
    "mensagem": "Olá, Thiago!",
    "processado": true
  }
}
```

---

## Tratamento de Erros Prático

### Cenário: Validar e Processar

```json
{
  "Comment": "Validar dados com tratamento de erro",
  "StartAt": "ValidarInput",
  "States": {
    "ValidarInput": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123456789012:function:Validador",
      "Retry": [
        {
          "ErrorEquals": ["States.TaskFailed"],
          "IntervalSeconds": 2,
          "MaxAttempts": 2,
          "BackoffRate": 2.0
        }
      ],
      "Catch": [
        {
          "ErrorEquals": ["ValidationError"],
          "ResultPath": "$.erro",
          "Next": "EnviarNotificacaoErro"
        },
        {
          "ErrorEquals": ["States.ALL"],
          "ResultPath": "$.erroInesperado",
          "Next": "EnviarAlerta"
        }
      ],
      "Next": "Processar"
    },
    "Processar": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123456789012:function:Processador",
      "Next": "Sucesso"
    },
    "EnviarNotificacaoErro": {
      "Type": "Task",
      "Resource": "arn:aws:sns:us-east-1:123456789012:topic/ValidationErrors",
      "Next": "Falha"
    },
    "EnviarAlerta": {
      "Type": "Task",
      "Resource": "arn:aws:sns:us-east-1:123456789012:topic/Alerts",
      "Next": "Falha"
    },
    "Sucesso": {
      "Type": "Succeed"
    },
    "Falha": {
      "Type": "Fail",
      "Error": "ProcessamentoFalhou",
      "Cause": "Veja CloudWatch Logs para detalhes"
    }
  }
}
```

**Fluxo:**
```
Validar → Sucesso → Processar → Fim
     ↓
  Falha → Retry 2x
     ↓
  Se falhar → Catch → Notificar → Fail
```

---

## Padrões Avançados

### Padrão 1: Map (Iteração)

Processar lista de itens:

```json
{
  "Comment": "Processar múltiplos itens",
  "StartAt": "ProcessarItens",
  "States": {
    "ProcessarItens": {
      "Type": "Map",
      "ItemsPath": "$.items",
      "MaxConcurrency": 5,
      "Iterator": {
        "StartAt": "ProcessarItem",
        "States": {
          "ProcessarItem": {
            "Type": "Task",
            "Resource": "arn:aws:lambda:us-east-1:123456789012:function:ProcessarUm",
            "End": true
          }
        }
      },
      "Next": "Concluido"
    },
    "Concluido": {
      "Type": "Succeed"
    }
  }
}
```

**Input:**
```json
{
  "items": [
    {"id": 1, "nome": "Item1"},
    {"id": 2, "nome": "Item2"},
    {"id": 3, "nome": "Item3"}
  ]
}
```

### Padrão 2: Parallel (Execução Paralela)

Executar múltiplas tasks em paralelo:

```json
{
  "Comment": "Executar em paralelo",
  "StartAt": "ProcessamentoParalelo",
  "States": {
    "ProcessamentoParalelo": {
      "Type": "Parallel",
      "Branches": [
        {
          "StartAt": "ProcessarBranchA",
          "States": {
            "ProcessarBranchA": {
              "Type": "Task",
              "Resource": "arn:aws:lambda:us-east-1:123456789012:function:TaskA",
              "End": true
            }
          }
        },
        {
          "StartAt": "ProcessarBranchB",
          "States": {
            "ProcessarBranchB": {
              "Type": "Task",
              "Resource": "arn:aws:lambda:us-east-1:123456789012:function:TaskB",
              "End": true
            }
          }
        }
      ],
      "Next": "AgregarResultados"
    },
    "AgregarResultados": {
      "Type": "Pass",
      "End": true
    }
  }
}
```

### Padrão 3: Choice (Decisão Condicional)

```json
{
  "Comment": "Lógica condicional",
  "StartAt": "Validar",
  "States": {
    "Validar": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.idade",
          "NumericGreaterThanEquals": 18,
          "Next": "ProcessarAdulto"
        },
        {
          "Variable": "$.tipo",
          "StringEquals": "premium",
          "Next": "ProcessarPremium"
        }
      ],
      "Default": "ProcessarPadrao"
    },
    "ProcessarAdulto": {
      "Type": "Pass",
      "Next": "Fim"
    },
    "ProcessarPremium": {
      "Type": "Pass",
      "Next": "Fim"
    },
    "ProcessarPadrao": {
      "Type": "Pass",
      "Next": "Fim"
    },
    "Fim": {
      "Type": "Succeed"
    }
  }
}
```

### Padrão 4: Wait + Retry

Esperar antes de tentar novamente:

```json
{
  "Comment": "Esperar e retentar",
  "StartAt": "TentarTarefa",
  "States": {
    "TentarTarefa": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...",
      "Catch": [
        {
          "ErrorEquals": ["States.ALL"],
          "Next": "EsperarAntesDeTentarNovamente"
        }
      ],
      "Next": "Sucesso"
    },
    "EsperarAntesDeTentarNovamente": {
      "Type": "Wait",
      "Seconds": 60,
      "Next": "TentarTarefaNovamente"
    },
    "TentarTarefaNovamente": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...",
      "Next": "Sucesso"
    },
    "Sucesso": {
      "Type": "Succeed"
    }
  }
}
```

---

## Testes e Debug

### 1. Visualizar Fluxo

No editor do Step Functions, há visualização gráfica automática. Útil para validar lógica.

### 2. Testar Execução

```bash
# Via AWS CLI
aws stepfunctions start-execution \
  --state-machine-arn arn:aws:states:us-east-1:123456789012:stateMachine:MinhaStateMachine \
  --input '{"nome":"Thiago"}'
```

### 3. Acompanhar Execução

```bash
# Ver status
aws stepfunctions describe-execution \
  --execution-arn arn:aws:states:us-east-1:123456789012:execution:MinhaStateMachine:exec-123

# Ver history
aws stepfunctions get-execution-history \
  --execution-arn arn:aws:states:us-east-1:123456789012:execution:MinhaStateMachine:exec-123
```

### 4. CloudWatch Logs

1. Console CloudWatch → Logs
2. Procure por `/aws/states/` 
3. Cada execução tem detalhes completos

### 5. Erros Comuns

| Erro | Causa | Solução |
|------|-------|---------|
| `States.Runtime` | Erro na JSON | Valide a syntax |
| `States.TaskFailed` | Lambda retornou erro | Verifique logs da Lambda |
| `States.Timeout` | Timeout de execução | Aumente `TimeoutSeconds` |
| `AccessDenied` | Permissão IAM | Atualize role IAM |

---

## Checklist de Implementação

- [ ] Role IAM criada com permissões corretas
- [ ] State machine JSON validada
- [ ] Testada localmente (syntax)
- [ ] Executada no console AWS
- [ ] Input/Output testados
- [ ] Tratamento de erros implementado
- [ ] CloudWatch Logs configurados
- [ ] Documentação escrita
- [ ] Pronto para produção

---

**Próximo:** Veja `APRENDIZADOS.md` para insights e lições aprendidas!
