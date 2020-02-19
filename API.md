## Create a new receipt

`POST /api/receipts`

### Request header
- `Content-Type: application/json`
- `Authorization: [token]`

### Request body
- Receipt data in JSON format

### Sample request
`curl -X POST -H "Content-Type: application/json" -H "Authorization: [token]" -d [receipt_data] https://some.domain/api/receipts`

### Responses
- Success
  - Status code: `200`