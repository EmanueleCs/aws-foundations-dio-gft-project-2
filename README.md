# 🧾 Fluxo de Processamento de Pedidos — AWS Step Functions

Projeto desenvolvido durante o **Bootcamp da DIO**, com o objetivo de praticar orquestração de serviços serverless na AWS utilizando o **AWS Step Functions**.

O fluxo simula o processamento de um pedido de e-commerce: gera os dados do pedido, salva no banco de dados e envia uma notificação de confirmação por e-mail.

## 🏗️ Arquitetura da Solução

O fluxo é composto por três etapas sequenciais, orquestradas pela State Machine:

1. **AWS Lambda** — gera os dados fictícios do pedido (id, cliente e valor total) em Python.
2. **Amazon DynamoDB** — salva o pedido gerado na tabela `Pedidos`.
3. **Amazon SNS** — publica uma notificação por e-mail confirmando o processamento do pedido.

![Diagrama do fluxo no Step Functions](stepfunctions_graph.png)

```mermaid
graph TD
    Start([Start]) --> Lambda[Lambda Invoke: Gerar Pedido]
    Lambda --> Dynamo[DynamoDB PutItem: Salvar Pedido]
    Dynamo --> SNS[SNS Publish: Enviar E-mail]
    SNS --> End([End])
```

## ⚙️ Serviços AWS utilizados

| Serviço | Função no fluxo |
|---|---|
| **AWS Step Functions** | Orquestra toda a execução do fluxo (state machine) |
| **AWS Lambda** | Gera os dados fictícios do pedido em Python |
| **Amazon DynamoDB** | Armazena o pedido processado (tabela `Pedidos`) |
| **Amazon SNS** | Envia a notificação de confirmação por e-mail |
| **AWS IAM** | Gerencia as permissões necessárias para a execução do fluxo |

## 🐍 Função Lambda (Python)

Responsável por gerar os dados fictícios do pedido, que são repassados para os próximos estados da máquina de estados:

```python
import json
import uuid
import random

def lambda_handler(event, context):
    # Gera dados ficticios para o pedido
    pedido_id = str(uuid.uuid4())[:8] 
    clientes_ficticios = ["Ana Silva", "Carlos Souza", "Mariana Costa", "Bruno Alves"]
    
    dados_pedido = {
        "id": pedido_id,
        "cliente": random.choice(clientes_ficticios),
        "total": random.randint(50, 500)
    }
    
    print(f"Pedido gerado com sucesso: {dados_pedido}")
    
    # Retorna o dicionario estruturado para os proximos estados
    return dados_pedido
```

## 📝 Definição da State Machine (Amazon States Language)

> ⚠️ Antes de colar no console do Step Functions, substitua o número da conta e a região pelos valores correspondentes ao seu ambiente AWS.

```json
{
  "Comment": "Fluxo completo de processamento, salvamento e notificacao por email",
  "StartAt": "Lambda Invoke",
  "States": {
    "Lambda Invoke": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": {
        "FunctionName": "arn:aws:lambda:us-east-1:SUA_CONTA_REAL:function:nome-da-sua-funcao"
      },
      "OutputPath": "$.Payload",
      "Next": "DynamoDB PutItem"
    },
    "DynamoDB PutItem": {
      "Type": "Task",
      "Resource": "arn:aws:states:::dynamodb:putItem",
      "Parameters": {
        "TableName": "Pedidos",
        "Item": {
          "id": { "S.$": "$.id" },
          "cliente": { "S.$": "$.cliente" },
          "total": { "N.$": "States.Format('{}', $.total)" }
        }
      },
      "ResultPath": null,
      "Next": "SNS Publish"
    },
    "SNS Publish": {
      "Type": "Task",
      "Resource": "arn:aws:states:::sns:publish",
      "Parameters": {
        "TopicArn": "arn:aws:sns:us-east-1:SUA_CONTA_REAL:NotificacaoPedidos",
        "Message.$": "States.Format('Ola {}! Seu pedido de ID {} foi processado com sucesso.', $.cliente, $.id)",
        "Subject": "Confirmacao de Processamento"
      },
      "End": true
    }
  }
}
```

## 🔒 Permissões IAM necessárias

Para que a State Machine execute sem erros de acesso (`403 AccessDenied`), a Role vinculada ao Step Functions precisa ter as seguintes políticas gerenciadas anexadas:

- **`AWSLambdaRole`** — permite invocar a função Lambda
- **`AmazonDynamoDBFullAccess`** — permite gravar dados na tabela `Pedidos`
- **`AmazonSNSFullAccess`** — permite publicar mensagens no tópico `NotificacaoPedidos`

## 🚀 Como testar

1. Crie a função Lambda com o código Python acima.
2. Crie a tabela `Pedidos` no DynamoDB (chave primária: `id`).
3. Crie um tópico SNS chamado `NotificacaoPedidos` e inscreva um e-mail para receber as notificações.
4. Crie a State Machine no Step Functions colando o código ASL (com os ARNs atualizados).
5. Anexe as políticas de permissão listadas acima à Role da State Machine.
6. Execute a State Machine e acompanhe o fluxo pelo diagrama gerado automaticamente no console.

## 📚 Material complementar

O arquivo `AWS_Foundations.png` contém um mapa mental com anotações de estudo sobre os principais fundamentos da AWS (IAM, EC2, EBS, AMI, S3, redes, bancos de dados, containers e mensageria) produzido ao longo do bootcamp.

## 🎓 Sobre o projeto

Projeto realizado como parte de um bootcamp da **[DIO (Digital Innovation One)](https://www.dio.me/)**, com foco em introdução à orquestração de serviços serverless na AWS através do Step Functions.