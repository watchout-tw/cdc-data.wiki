## Create a new receipt

`POST /receipts`

### Request header
`Authorization: [token]`

### Request parameters
Data: receipt data in JSON format

### Sample request
`curl -X POST -H "Authorization: <TOKEN>" -d '{"type": "text", "message": "I am a text message", "timestamp": 1581330989}' https://some.domain/receipts`

### Response
Status code: `200`
