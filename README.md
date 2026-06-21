# AWS Step Functions - Consolidação de Workflows Automatizados

> Documentação técnica consolidada do desafio prático de AWS Step Functions via DIO

## 📋 Sobre este Projeto

Este repositório documenta minha jornada de aprendizado em **AWS Step Functions**, consolidando workflows automatizados na AWS. É um material de suporte para estudos e referência para futuras implementações de orquestrações serverless.

**Período:** GFT AWS Bootcamp via DIO  
**Objetivo:** Consolidar conceitos de automação de workflows com AWS Step Functions

---

## 🎯 Objetivos de Aprendizagem

Ao concluir este desafio, demonstro capacidade de:

- ✅ Aplicar conceitos aprendidos em ambiente prático
- ✅ Documentar processos técnicos de forma clara e estruturada
- ✅ Utilizar o GitHub como ferramenta de compartilhamento de documentação técnica
- ✅ Orquestrar workflows serverless com AWS Step Functions
- ✅ Integrar Step Functions com outros serviços AWS (Lambda, SNS, SQS, etc.)

---

## 📚 Conteúdo do Repositório

```
.
├── README.md                      # Este arquivo
├── CONCEITOS.md                  # Definições e conceitos-chave
├── IMPLEMENTACOES.md             # Guia prático de implementações
├── APRENDIZADOS.md               # Insights e lições aprendidas
├── EXEMPLOS/
│   ├── fluxo-basico.json        # Exemplo: State Machine simples
│   ├── fluxo-com-lambda.json    # Exemplo: Integração com Lambda
│   └── fluxo-tratamento-erros.json  # Exemplo: Error handling
└── images/                        # Capturas de tela (opcional)
    ├── step-functions-console.png
    ├── state-machine-editor.png
    └── metricas-execucao.png
```

---

## 🚀 Conceitos-Chave Abordados

### O que é AWS Step Functions?

AWS Step Functions é um serviço de orquestração serverless que permite construir e executar workflows visuais que coordenam componentes distribuídos da AWS usando máquinas de estado.

### Componentes Principais

1. **State Machine (Máquina de Estado)**
   - Define o fluxo lógico do workflow
   - Escrita em Amazon States Language (JSON)
   - Pode conter múltiplos estados

2. **Estados (States)**
   - Task (executa trabalho)
   - Choice (decisões condicionais)
   - Wait (atraso/espera)
   - Parallel (execução paralela)
   - Pass (passa dados)
   - Fail (falha intencional)
   - Succeed (sucesso intencional)

3. **Execução (Execution)**
   - Instância individual de uma state machine
   - Pode ser disparada manualmente ou por eventos

### Fluxo Típico

```
Início → Task (Lambda) → Choice (Validação) 
  ├─→ Sucesso → Task (Processar) → Fim
  └─→ Erro → Task (Notificar) → Fim
```

---

## 💡 Aprendizados Principais

### 1. Integração Nativa com Serviços AWS
Step Functions se integra nativamente com:
- AWS Lambda
- Amazon DynamoDB
- Amazon SNS / SQS
- Amazon EC2
- AWS Batch
- Amazon ECS
- E muito mais

### 2. Tratamento de Erros
Implementação robusta com:
- Try-catch patterns em JSON
- Retry policies configuráveis
- Fallback states
- Dead letter queues (DLQ)

### 3. Monitoramento e Observabilidade
- Rastreamento completo de execuções
- CloudWatch Logs integrado
- Métricas em tempo real
- Histórico detalhado de cada estado

### 4. Custo-Benefício
- Sem servidor = sem gerenciamento de infraestrutura
- Pay-per-use: pagamento por transição de estado
- Escalabilidade automática
- Alta disponibilidade garantida

---

## 🔧 Implementações Práticas

### Exemplo 1: Workflow Simples

```json
{
  "Comment": "Fluxo básico com Task e Pass",
  "StartAt": "SaudaçãoInicial",
  "States": {
    "SaudaçãoInicial": {
      "Type": "Pass",
      "Result": "Bem-vindo ao Step Functions!",
      "ResultPath": "$.mensagem",
      "Next": "Fim"
    },
    "Fim": {
      "Type": "Succeed"
    }
  }
}
```

### Exemplo 2: Integração com Lambda

```json
{
  "Comment": "Executar Lambda e processar resultado",
  "StartAt": "ExecutarLambda",
  "States": {
    "ExecutarLambda": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGION:ACCOUNT:function:FUNCTION_NAME",
      "Next": "ProcessarResultado"
    },
    "ProcessarResultado": {
      "Type": "Pass",
      "End": true
    }
  }
}
```

### Exemplo 3: Tratamento de Erros

```json
{
  "Comment": "Fluxo com error handling",
  "StartAt": "TariscaPerigosa",
  "States": {
    "TariscaPerigosa": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...",
      "Catch": [
        {
          "ErrorEquals": ["States.ALL"],
          "ResultPath": "$.erro",
          "Next": "NotificarErro"
        }
      ],
      "End": true
    },
    "NotificarErro": {
      "Type": "Pass",
      "End": true
    }
  }
}
```

---

## 📖 Como Usar Este Repositório

1. **Entender os Conceitos**
   - Leia `CONCEITOS.md` para definições e fundamentos

2. **Explorar Implementações**
   - Consulte `IMPLEMENTACOES.md` para guias práticos
   - Veja exemplos em `EXEMPLOS/` para referência

3. **Aprender com Insights**
   - Visite `APRENDIZADOS.md` para lições aprendidas

4. **Aplicar na Prática**
   - Adapte os templates para seus casos de uso
   - Customize as state machines conforme necessário

---

## 🔗 Recursos Úteis

### Documentações Oficiais
- [AWS Step Functions Official Docs](https://docs.aws.amazon.com/step-functions/)
- [Amazon States Language Spec](https://states-language.net/spec.html)
- [AWS Step Functions Best Practices](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-concepts.html)

### Ferramentas
- [Step Functions Local](https://github.com/aws/aws-stepfunctions-local) - Para testes locais
- [AWS SAM](https://aws.amazon.com/serverless/sam/) - Infrastructure as Code
- [AWS CloudFormation](https://aws.amazon.com/cloudformation/) - Template management

### Materiais de Aprendizado
- AWS Skill Builder - Step Functions Path
- A Cloud Guru - Step Functions Course
- Linux Academy - Serverless Workflows

---

## 📊 Estrutura de Estudo

```
Semana 1: Conceitos Fundamentais
├─ O que são Step Functions
├─ Estados básicos (Pass, Succeed, Fail)
└─ Criando primeira state machine

Semana 2: Integrações
├─ Integração com Lambda
├─ Integração com DynamoDB
└─ Padrões de comunicação (SNS, SQS)

Semana 3: Padrões Avançados
├─ Parallel execution
├─ Choice states e lógica condicional
└─ Error handling robusto

Semana 4: Operação
├─ Monitoramento e debugging
├─ Otimização de custos
└─ Casos de uso em produção
```

---

## 🎓 Conclusões

AWS Step Functions fornece uma forma elegante e eficiente de orquestrar workflows complexos na AWS sem gerenciar servidores. Os conceitos aprendidos aqui são aplicáveis a:

- Pipelines de processamento de dados
- Orquestração de microsserviços
- Automação de processos empresariais
- Workflows de aprovação multi-passo
- Orquestração de tarefas assíncronas

---

## 📝 Histórico de Atualizações

| Data | Alteração |
|------|-----------|
| 2026-06-21 | Estrutura inicial e conceitos fundamentais |
| -     | (Atualizações futuras) |

---

## 👤 Autor

**Thiago Quilice Victorino**  
Junior Data Engineer | GFT AWS Bootcamp | DIO

---

## 📄 Licença

Este repositório é fornecido como material educacional. Sinta-se livre para usar, modificar e compartilhar para fins de aprendizado.

---

**Última atualização:** Junho 2026  
**Status:** Em desenvolvimento durante o bootcamp
