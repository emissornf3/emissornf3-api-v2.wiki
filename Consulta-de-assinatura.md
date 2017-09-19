

**URL de requisição:**
https://portal.emissornf3.com.br/api/v2/assinatura/consulta



**Método:**
* POST



**Cabeçalho da requisição:**
* Authorization: Bearer token_temporario_recebido_no_login


**Variáveis necessárias:**
* token_request: token_request recebido ao efetuar login


***



**Exemplo de requisição:**

`{
	"token_request": "seu_token_request"
}`


***


**Retorno esperado em caso de sucesso:**


    "success": true,
    "log": "",
    "assinatura": {
        "valido_ate": "2017-09-28 23:59:59",
        "valor_pago": "69.90",
        "quantidade_nf_consumidor_permitido": 70,
        "quantidade_nf_consumidor_emitido": 0,
        "quantidade_nf_produto_permitido": 70,
        "quantidade_nf_produto_emitido": 0,
        "quantidade_nf_servico_permitido": 70,
        "quantidade_nf_servico_emitido": 0
    }

****success:**** deverá retornar "true" indicando sucesso.

****valido_ate:**** Data e hora em que a assinatura expira.

****valor_pago:**** Valor pago ao realizar a contratação do plano referente a assinatura em vigor.

****quantidade_nf_consumidor_permitido e quantidade_nf_consumidor_emitido:**** Exibe a quantidade máxima de notas fiscais de consumidor permitidas para emissão de seu usuário no período em vigor, de acordo com o plano contrato. E exibe quantidade de notas fiscais de consumidor já emitidas no período em vigor.

****quantidade_nf_produto_permitido e quantidade_nf_produto_emitido:**** Exibe a quantidade máxima de notas fiscais de produto permitidas para emissão de seu usuário no período em vigor, de acordo com o plano contrato. E exibe quantidade de notas fiscais de produto já emitidas no período em vigor.


****quantidade_nf_servico_permitido e quantidade_nf_servico_emitido:**** Exibe a quantidade máxima de notas fiscais de serviços permitidas para emissão de seu usuário no período em vigor, de acordo com o plano contrato. E exibe quantidade de notas fiscais de serviços já emitidas no período em vigor.

***

**Exemplo de retorno sem sucesso:**


    "success": false,

    "log": "token_request inválido"



