# Atividade individual 2 — Mensageria

Infraestrutura de Software · ADS · CESAR School · 2026.2

Comunicação assíncrona com fila compatível com o Amazon SQS: um **produtor** publica pedidos de guia de transporte do Rota Vital, e **consumidores** retiram, processam e só então confirmam (apagam) cada mensagem.

## Caminho escolhido

**Caminho A: ElasticMQ local** (em Docker), que implementa a mesma API do Amazon SQS. Para usar o SQS de verdade, basta remover `endpoint_url` e as credenciais falsas do `boto3.client(...)` e informar a região da fila.

## Estrutura

```
.
├── produtor.py      # publica 20 pedidos válidos + 1 inválido
├── consumidor.py    # recebe, processa e só depois apaga a mensagem
├── evidencias/      # prints dos comandos e das saídas
│   └── logs/        # texto integral de cada saída
└── README.md
```

## Pré-requisitos

- Docker Desktop
- AWS CLI v2
- Python 3.12+ e boto3 (`pip install boto3`)

## Como rodar

### 1. Subir o ElasticMQ (terminal 1, deixar rodando)

```bash
docker run --rm -p 9324:9324 softwaremill/elasticmq-native
```

### 2. Criar a fila com visibility timeout de 15 s (terminal 2)

Git Bash / WSL:

```bash
export AWS_ACCESS_KEY_ID=x AWS_SECRET_ACCESS_KEY=x AWS_DEFAULT_REGION=us-east-1
aws sqs create-queue --queue-name guias --attributes VisibilityTimeout=15 \
  --endpoint-url http://localhost:9324
```

PowerShell:

```powershell
$env:AWS_ACCESS_KEY_ID='x'; $env:AWS_SECRET_ACCESS_KEY='x'; $env:AWS_DEFAULT_REGION='us-east-1'
aws sqs create-queue --queue-name guias --attributes VisibilityTimeout=15 --endpoint-url http://localhost:9324
```

Saída esperada:

```json
{ "QueueUrl": "http://localhost:9324/000000000000/guias" }
```

Conferir o atributo:

```bash
aws sqs get-queue-attributes --queue-url http://localhost:9324/000000000000/guias \
  --attribute-names VisibilityTimeout --endpoint-url http://localhost:9324
```

### 3. Experimento 1: um consumidor

```bash
python consumidor.py     # terminal 2
python produtor.py       # terminal 3
```

Resultado observado: as 20 guias (`G-R-001` a `G-R-020`) foram geradas em ordem, em cerca de 2 s. A mensagem inválida voltou a cada ~15 s, com `ApproximateReceiveCount` aumentando:

```
13:40:53 20612 falhou; volta para a fila: mensagem sem requisicaoId {'ApproximateReceiveCount': '1'}
13:41:07 20612 falhou; volta para a fila: mensagem sem requisicaoId {'ApproximateReceiveCount': '2'}
13:41:22 20612 falhou; volta para a fila: mensagem sem requisicaoId {'ApproximateReceiveCount': '3'}
13:41:37 20612 falhou; volta para a fila: mensagem sem requisicaoId {'ApproximateReceiveCount': '4'}
```

Ao final, a fila tinha `ApproximateNumberOfMessages: 0` e `ApproximateNumberOfMessagesNotVisible: 1`: só sobrou a inválida, "escondida" durante o visibility timeout.

### 4. Experimento 2: dois consumidores

Parar tudo (Ctrl+C), limpar a fila e abrir **dois** terminais com o consumidor:

```bash
aws sqs purge-queue --queue-url http://localhost:9324/000000000000/guias --endpoint-url http://localhost:9324
python consumidor.py     # terminal A
python consumidor.py     # terminal B
python produtor.py       # terminal C
```

Resultado observado:

| Consumidor (PID) | Guias processadas | Total |
|---|---|---|
| A (21136) | R-002, R-004, R-005, R-008, R-010, R-014, R-015, R-017, R-018, R-020 | 10 |
| B (25272) | R-001, R-003, R-006, R-007, R-009, R-011, R-012, R-013, R-016, R-019 | 10 |

Cada guia foi gerada **uma única vez**, por um só consumidor, e a divisão ficou equilibrada. A sequência não é contínua em nenhum dos dois: cada consumidor pegou números "salteados", e as duas saídas foram impressas ao mesmo tempo.

A mensagem inválida passou pelos dois consumidores, alternando a cada ~15 s:

| Horário | PID | ApproximateReceiveCount |
|---|---|---|
| 13:41:51 | 21136 (A) | 1 |
| 13:42:06 | 25272 (B) | 2 |
| 13:42:21 | 21136 (A) | 3 |
| 13:42:36 | 25272 (B) | 4 |

## Evidências

Pasta [`evidencias/`](evidencias/). As imagens mostram as saídas reais dos comandos, executados em 01/12/2026; o texto integral de cada saída está em [`evidencias/logs/`](evidencias/logs/).

| Evidência | O que mostra |
|---|---|
| ![](evidencias/01-elasticmq-no-ar.png) `01-elasticmq-no-ar.png` | container `softwaremill/elasticmq-native` rodando na porta 9324 |
| ![](evidencias/02-fila-criada.png) `02-fila-criada.png` | fila `guias` criada com `VisibilityTimeout=15` |
| ![](evidencias/03-um-consumidor.png) `03-um-consumidor.png` | 21 mensagens enviadas; 20 guias geradas; a inválida voltando a cada 15 s |
| ![](evidencias/04-dois-consumidores.png) `04-dois-consumidores.png` | dois PIDs dividindo as mensagens (10/10) e a inválida alternando entre eles |


O consumidor é o código do enunciado, com uma única mudança: imprime o horário (`HH:MM:SS`) e o PID em cada linha, para dar para ver o intervalo de 15 s nas reentregas.

## Respostas

**1. Por que o consumidor só apaga a mensagem depois de processar? O que aconteceria se apagasse antes?**

Na fila, receber uma mensagem não é o mesmo que tirá-la de lá. Ela só sai de vez quando o consumidor chama `delete_message`, que funciona como um "ok, terminei". Apagando só depois de processar, se o consumidor travar ou der erro no meio do caminho, a mensagem continua na fila e volta depois do visibility timeout para alguém tentar de novo. Foi isso que aconteceu com a mensagem inválida no teste: deu erro, não foi apagada e voltou. Se o consumidor apagasse antes de processar, qualquer falha no processamento faria o pedido sumir: o hospital pediria a guia, ela nunca seria gerada e nada indicaria o problema.

**2. Com dois consumidores, como as mensagens se dividiram? A ordem foi mantida? O que a documentação do SQS diz sobre ordem nas filas padrão?**

Dividiram-se meio a meio: 10 guias para o PID 21136 e 10 para o PID 25272, sem nenhuma repetida. A ordem não foi mantida. O consumidor A pegou R-002, R-004, R-005, R-008..., o B pegou R-001, R-003, R-006, R-007..., e os dois processaram ao mesmo tempo, então não existe mais uma sequência única de R-001 a R-020. Mesmo com um consumidor só, a ordem que vi foi uma coincidência, não uma garantia. A documentação do SQS diz que a fila Standard faz *best-effort ordering*: tenta manter a ordem de envio, mas as mensagens podem chegar fora de ordem. Quem precisa de ordem garantida deve usar uma fila FIFO.

**3. A fila padrão garante entrega pelo menos uma vez, e a mesma mensagem pode chegar duas vezes. O que isso exige do consumidor? Como vocês o tornariam idempotente?**

O consumidor precisa estar preparado para receber a mesma mensagem mais de uma vez sem causar estrago, ou seja, precisa ser **idempotente**. No Rota Vital, isso significa não gerar duas guias para a mesma requisição. Uma duplicata pode acontecer, por exemplo, se o consumidor processar a mensagem e cair antes do `delete_message`: ela volta e é processada de novo. Para evitar isso eu usaria o `requisicaoId` como chave única: antes de emitir, o consumidor consulta um banco (ou Redis/DynamoDB) para saber se a guia daquela requisição já existe. Se já existe, ele só apaga a mensagem e segue. Uma restrição `UNIQUE` em `requisicaoId` na tabela de guias também garante isso no próprio banco, mesmo com dois consumidores ao mesmo tempo.

**4. Expliquem o visibility timeout com o que viram na mensagem inválida. Para que serve uma DLQ?**

Quando um consumidor recebe uma mensagem, ela não sai da fila: fica "escondida" dos outros consumidores durante o visibility timeout, que aqui era de 15 s. É o prazo que o consumidor tem para processar e apagar. A mensagem inválida dava erro e não era apagada, então a cada 15 s ela reaparecia e era entregue de novo. No log dá para ver isso nos horários 13:41:51, 13:42:06, 13:42:21 e 13:42:36, com o `ApproximateReceiveCount` indo de 1 a 4 e alternando entre os dois PIDs. No meio desse ciclo, a fila mostrava 0 mensagens visíveis e 1 "not visible". O problema é que essa mensagem nunca vai dar certo e ficaria voltando para sempre, gastando processamento (uma *poison message*). A **DLQ** (fila de mensagens mortas) serve para isso: configura-se um `maxReceiveCount` (por exemplo, 3) e, depois desse número de tentativas, a mensagem é movida para uma fila separada, onde alguém pode analisá-la sem travar a fila principal.

**5. No Rota Vital, qual a diferença entre o hospital chamar a emissão de guia diretamente (síncrono) e passar por uma fila (assíncrono)? O que se ganha e o que se perde?**

No modelo síncrono, o hospital chama o serviço e espera a guia na resposta: se o serviço estiver fora ou lento, o hospital recebe erro ou fica esperando. Com a fila, o hospital só publica o pedido e segue em frente; o serviço de guias processa quando puder.

- **Ganha-se:** desacoplamento (o hospital não depende de o emissor estar no ar), tolerância a falhas (o pedido fica guardado na fila e é reprocessado), absorção de picos e escala horizontal (basta adicionar consumidores).
- **Perde-se:** resposta imediata (o hospital não recebe a guia na hora; precisa de outro mecanismo, como callback, consulta ou notificação), mais complexidade (idempotência, DLQ, monitoramento da fila), consistência eventual e ordem não garantida, e depuração mais difícil.

## Uso de IA

- **Ferramenta:** Claude Code
- **Finalidade:**
  - resumir o enunciado e explicar sobre o desafio proposto;
  - criar `produtor.py` e `consumidor.py` a partir do código do enunciado (acrescentando horário e PID nas mensagens do consumidor);

- **Como validei:**
  - rodei o codigo e o docker com o ElasticMQ localmente e testei o codigo gerado.
  - conferi nos logs que as 21 mensagens foram enviadas, que as 20 guias foram geradas uma única vez, que os dois consumidores dividiram o trabalho e que a mensagem inválida voltava a cada ~15 s;
  - entendi o fluxo de troca de mensagens entre consumidor e consumidor
  - imagens necessárias com as evidências do funcionamento, a partir das saídas reais dos comandos
