

**URL de requisição:**
https://portal.emissornf3.com.br/api/v2/login


**Variáveis necessárias:**
* email
* password


**Exemplo de requisição:**

`{
	"email": "seu.email@dominio.com.br",
	"password": "sua_senha"
}`

**Retorno esperado em caso de sucesso:**

`{

    "token_request": "MSNjb250YXRvQGVtaXNzb3JuZjMuY29tLmJy",

    "token": {
        "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjEsImlzcyI6Imh0dHBzOi8vcG9ydGFsLmVtaXNzb3JuZjMuY29tLmJyL2FwaS92Mi9sb2dpbiIsImlhdCI6MTUwNTgzODAzMywiZXhwIjoxNTA1ODQxNjMzLCJuYmYiOjE1MDU4MzgwMzMsImp0aSI6IlhIQWN1U1BSeDd0MlVjeXoifQ.JR7J8wOa82nZ4nftnc9Fsyk2_Z3U-DH3wOqUh35ITfo"
    },

    "success": true

}`