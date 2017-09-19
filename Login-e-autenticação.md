

**URL de requisição:**
https://portal.emissornf3.com.br/api/v2/login


**Variáveis necessárias:**
* email
* password


***



**Exemplo de requisição:**

`{
	"email": "seu.email@dominio.com.br",
	"password": "sua_senha"
}`


***


**Retorno esperado em caso de sucesso:**


    "token_request": "chave_acesso_empresa_logada",

    "token": {
        "token": "token_temporario_acesso_api"
    },

    "success": true

****success:**** deverá retornar "true" indicando sucesso.

****token_request:**** será retornado uma chave de acesso para o usuário, realizar as demais requisições no sistema (todas as outras funções necessitam que token_request esteja informado entre os parâmetros).

****token->token:**** contém um token temporário de autenticação, que permite realizar requisições na API, durante prazo de 60 minutos. Deverá ser informado através da variável "Authorization" do cabeçalho, nas demais requisições. Exemplo: Authorization = Bearer 1234567890asdfghjkl


***

**Exemplo de retorno sem sucesso:**


    "success": false,

    "code": 12,

    "log": "E-mail ou senha inválida"



