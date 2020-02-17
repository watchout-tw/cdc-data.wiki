## Create a new receipt

`POST /receipts`

### Request header
`Authorization: [token]`

### Request parameters
Data: receipt data in JSON format

### Sample request
`curl -X POST -H "Content-Type: application/json" -H "Authorization: <TOKEN>" -d <RECEIPT_DATA> https://some.domain/receipts`

### Response
Status code: `200`