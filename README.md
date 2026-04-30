# README - Sesión 03: Reto disponibilización de nuevo endpoint en API Gateway

## 📌 Descripción del reto

En esta actividad se realizó la habilitación de un nuevo endpoint público en **Amazon API Gateway**, integrado con **Amazon SQS**, una función **AWS Lambda** y almacenamiento en **Amazon DynamoDB**.

El objetivo fue construir un flujo serverless capaz de recibir mensajes vía HTTP POST, enviarlos a una cola SQS, procesarlos automáticamente mediante Lambda y registrar el resultado final en DynamoDB.

---

## 🏗️ Arquitectura implementada

```text
Cliente HTTP (POST)
        │
        ▼
Amazon API Gateway
        │
        ▼
Amazon SQS (msg-pipeline-queue)
        │
        ▼
AWS Lambda (msg-pipeline-processor)
        │
        ▼
Amazon DynamoDB (msg-pipeline-messages)
```

## ⚙️ Servicios AWS utilizados

- Amazon API Gateway  
- Amazon Simple Queue Service (SQS)  
- AWS Lambda  
- Amazon DynamoDB  
- Amazon CloudWatch Logs  

## 🚀 Implementación realizada

### 1️⃣ Endpoint en API Gateway

- Recurso: `/messages`
- Método: `POST`
![image.png](https://raw.githubusercontent.com/bucketio/img6/main/2026/04/30/1777528662544-4fc194f8-cfda-4c2f-9e09-9f1a862e7447.png 'image.png')

![image.png](https://raw.githubusercontent.com/bucketio/img19/main/2026/04/30/1777528428016-bef3f85d-2d81-4d42-b208-443c71f760df.png 'image.png')



### 2️⃣ Cola SQS

- `msg-pipeline-queue`
- ![image.png](https://raw.githubusercontent.com/bucketio/img7/main/2026/04/30/1777528542136-978c1817-741c-4d52-a651-e17890d95b37.png 'image.png')


### 3️⃣ Lambda

- `msg-pipeline-processor`
- ![image.png](https://raw.githubusercontent.com/bucketio/img2/main/2026/04/30/1777528582605-60373b08-76fe-49d2-95e5-e47339ad578f.png 'image.png')
- ![image.png](https://raw.githubusercontent.com/bucketio/img16/main/2026/04/30/1777528832767-0253a97f-7cd6-41ab-8384-b490b3746dc6.png 'image.png')



### 4️⃣ DynamoDB

- Tabla: `msg-pipeline-messages`
- ![image.png](https://raw.githubusercontent.com/bucketio/img3/main/2026/04/30/1777528614028-98fc93f5-038e-4d79-9cad-2e35148861ae.png 'image.png')


## 🌐 Endpoint público habilitado

```text
POST https://9uavapjlqk.execute-api.us-east-1.amazonaws.com/prod/messages
```

## 🧪 Ejemplo de prueba

```bash
curl --location --request POST 'https://9uavapjlqk.execute-api.us-east-1.amazonaws.com/prod/messages' \
--header 'Content-Type: application/json' \
--data-raw '{
  "recipientEmail": "alumno@ankuacademy.com",
  "subject": "Prueba AWS",
  "messageBody": "Mensaje enviado desde API Gateway"
}'
```

## ✅ Resultado esperado

- Respuesta HTTP 200 inmediata
- Mensaje enviado a SQS
- Lambda procesa el mensaje
- DynamoDB registra estado `COMPLETED`

## 🎯 Conclusión

Se logró implementar correctamente una arquitectura serverless en AWS integrando API Gateway, SQS, Lambda y DynamoDB, cumpliendo los requisitos del taller.
