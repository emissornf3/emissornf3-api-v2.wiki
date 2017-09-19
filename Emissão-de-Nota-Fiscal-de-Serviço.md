

**URL de requisição:**
https://portal.emissornf3.com.br/api/v2/nf-servicos/add



**Método:**
* POST



**Cabeçalho da requisição:**
* Authorization: Bearer token_temporario_recebido_no_login


**Variáveis obrigatórias:**
* token_request: token_request recebido ao efetuar login
* cliente_tipo: enviar "J" para pessoa jurídica ou "F" para pessoa física
* cliente_razao_social: razão social ou nome completo do destinatário
* cliente_cnpj_cpf: CNPJ ou CPF válido do destinatário. Necessário enviar sem utilização de máscara
* cliente_endereco: logradouro do destinatário
* cliente_endereco_numero: numeração referente ao endereço
* cliente_bairro: bairro do destinatário
* cliente_cep: CEP do destinatário. Necessário enviar sem utilização de máscara. O envio de CEP que não consta na base de dados dos Correios, ocasionará insucesso na emissão da nota fiscal, pois através do CEP é realizada a consulta da cidade e código do município no IBGE
* cliente_uf: UF de localização do destinatário
* cliente_email: E-mail principal do destinatário
* valor_servico: Valor referente aos serviços prestados. Obrigatório ser maior que 0.00
* valor_deducao: valor das deduções. Caso não se aplique, informar "0.00"
* valor_desconto: valor de desconto referente ao valor total da nota fiscal. Caso não se aplique, informar "0.00"
* iss_retido: informar "true" para confirmação de ISS retido em nota fiscal ou "false" para não aplicar
* codigo_municipal_servico: código do serviço no município de inscrição do emitente. Necessário enviar sem utilização de máscara
* codigo_nacional_servico:  código nacional do serviço (LC116). Necessário enviar sem utilização de máscara
* tributacao_servico: código do tipo de tributação do serviço a ser realizada. Valores esperados: "T" (Tributado no município), "I" (Operação isenta ou não tributável, executadas no município), "F" (Tributado fora do município), "C" (Cancelada), "E" (Extraviada) ou "J" (ISS Suspenso por Decisão Judicial)
* discriminacao_servico: campo texto para discriminação dos serviços prestados (enviar no máximo 800 caracteres)

**Variáveis opcionais:**
* cliente_inscricao_municipal: Inscrição Municipal do destinatário. Necessário enviar sem utilização de máscara
* cliente_inscricao_estadual: Inscrição Estadual do destinatário. Necessário enviar sem utilização de máscara
* cliente_tipo_endereco: enviar "C" para endereço comercial ou "R" para residencial. Caso não seja informado, a API irá indicar os valores padrões "C" para pessoa jurídica ou "R" para pessoa física
* cliente_complemento: complemento referente ao endereço do destinatário
* aliquota_ir: alíquota de Imposto de Renda. Caso não seja informado, o valor utilizado será 0.00
* aliquota_csll: alíquota de Contribuição Social sobre o Lucro Líquido. Caso não seja informado, o valor utilizado será 0.00
* aliquota_pis: alíquota de PIS. Caso não seja informado, o valor utilizado será 0.00
* aliquota_cofins: alíquota de COFINS. Caso não seja informado, o valor utilizado será 0.00
* aliquota_inss: alíquota de INSS. Caso não seja informado, o valor utilizado será 0.00
* aliquota_iss: alíquota de ISS. Caso não seja informado, o valor utilizado será o valor previamente cadastrado, conforme informado no item _pré-requisitos_
* aliquota_tributo: alíquota de tributação do serviço. Caso não seja informado, o valor utilizado será o valor previamente cadastrado, conforme informado no item _pré-requisitos_


***



**Exemplo de requisição:**


    "token_request":"seu_token_request",
    "cliente_tipo":"C",
    "cliente_razao_social":"JOSE DA SILVA SANTOS",
    "cliente_cnpj_cpf":"08051650000178",
    "cliente_inscricao_municipal":"",
    "cliente_inscricao_estadual":"863619539811",
    "cliente_tipo_endereco":"C",
    "cliente_endereco":"Parque Anhangabaú",
    "cliente_endereco_numero":"10",
    "cliente_complemento":"",
    "cliente_bairro":"Centro",
    "cliente_cep":"01007040",
    "cliente_uf":"SP",
    "cliente_email":"jose@emissornf3.com.br",
    "codigo_nacional_servico":"0102",
    "codigo_municipal_servico":"01234",
    "iss_retido":true,
    "tributacao_servico":"T",
    "valor_servico":"1000.00",
    "valor_deducao":"0.00",
    "valor_desconto":"0.00",
    "aliquota_iss":"5.00",
    "discriminacao_servico":"DESENVOLVIMENTO DE SOFTWARE SOB ENCOMENDA"


***


**Retorno esperado em caso de sucesso:**


    

****success:**** deverá retornar "true" indicando sucesso.

****log:**** Log de retorno da API.



***

**Exemplo de retorno sem sucesso:**

    "success": false,
    "log": "- CEP do cliente não encontrado na base de dados dos Correios. Verifique se o CEP está correto",
    "nfServico": null



