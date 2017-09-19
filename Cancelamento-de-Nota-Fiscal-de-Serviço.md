
**URL de requisição:**
https://portal.emissornf3.com.br/api/v2/nf-servicos/cancel



**Método:**
* POST



**Cabeçalho da requisição:**
* Authorization: Bearer token_temporario_recebido_no_login


**Variáveis obrigatórias:**
* token_request: token_request recebido ao efetuar login
* nf_numero: número da nota fiscal a ser cancelada
* nf_cancelamento: justificativa de cancelamento da nota fiscal. Enviar texto entre 15 e 200 caracteres


***



**Exemplo de requisição:**


    "token_request":"seu_token_request",
    "nf_numero": "1234",
    "nf_cancelamento": "Nota fiscal emitida incorretamente"


***


**Retorno esperado em caso de sucesso:**


    "success": false,
    "log": "- Motivo do cancelamento não informado"

    

****success:**** deverá retornar "true" indicando sucesso.

****log:**** Log de retorno da API.


***

**Exemplos de retorno sem sucesso:**

Exemplo 1: 

    "success": false,
    "log": "- Motivo do cancelamento não informado"


Exemplo 2:

    "success": false,
    "log": "Cancelamento realizado em: 19/09/2017 - 16:45. Justificativa: Nota fiscal emitida incorretamente"


