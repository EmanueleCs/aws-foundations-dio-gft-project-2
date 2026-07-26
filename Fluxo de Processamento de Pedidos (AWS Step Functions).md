Este fluxo orquestra uma arquitetura serverless simples que gera dados de um pedido em Python, salva as informações em um banco NoSQL (DynamoDB) e dispara uma notificação por e-mail (SNS).

## 📊 Gráfico do Fluxo (Mermaid)

```mermaid
graph TD
    Start([Start]) --> Lambda[Lambda Invoke: Gerar Pedido]
    Lambda --> Dynamo[DynamoDB PutItem: Salvar Pedido]
    Dynamo --> SNS[SNS Publish: Enviar E-mail]
    SNS --> End([End])
```

## 📝 Código ASL (Amazon States Language)

Substitua os valores com `SUA_CONTA_REAL` e a `REGIAO` correspondentes ao seu console AWS antes de colar no Step Functions.

```json
{
  "Comment": "Fluxo completo de processamento, salvamento e notificacao por email",
  "StartAt": "Lambda Invoke",
  "States": {
    "Lambda Invoke": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": {
        "FunctionName": "arn:aws:lambda:us-east-1:216141407881:function:nome-da-sua-funcao"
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
          "id": {
            "S.$": "$.id"
          },
          "cliente": {
            "S.$": "$.cliente"
          },
          "total": {
            "N.$": "States.Format('{}', $.total)"
          }
        }
      },
      "ResultPath": null,
      "Next": "SNS Publish"
    },
    "SNS Publish": {
      "Type": "Task",
      "Resource": "arn:aws:states:::sns:publish",
      "Parameters": {
        "TopicArn": "arn:aws:sns:us-east-1:216141407881:NotificacaoPedidos",
        "Message.$": "States.Format('Ola {}! Seu pedido de ID {} foi processado com sucesso.', $.cliente, $.id)",
        "Subject": "Confirmacao de Processamento"
      },
      "End": true
    }
  }
}
```

## 🐍 Código da Função Lambda (Python)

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

## 🔒 Políticas de Permissão Necessárias (IAM Role)

Para que a máquina de estados funcione sem erros de acesso (403 AccessDenied), a Role vinculada ao Step Functions (`StepFunctions-fluxo_teste-role-4uxo408sv`) precisa das seguintes políticas gerenciadas anexadas:

*   **`AWSLambdaRole`** (Permite invocar a função Python)
*   **`AmazonDynamoDBFullAccess`** (Permite gravar dados na tabela `Pedidos`)
*   **`AmazonSNSFullAccess`** (Permite disparar os e-mails através do tópico `NotificacaoPedidos`)
![[stepfunctions_graph.png]]