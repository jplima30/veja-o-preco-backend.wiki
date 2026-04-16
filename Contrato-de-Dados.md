# 📜 Contrato de Dados Unificado

Este documento define o padrão obrigatório de resposta para **todas** as Cloud Functions do backend. Isso garante que o App iOS receba dados consistentes independente da origem (Scraping Direto ou I.A.).

## Estrutura de Resposta (JSON)

Toda função de busca de encarte deve retornar um objeto JSON com a seguinte estrutura:

### 1. Cabeçalho (Metadata)
| Campo | Tipo | Descrição |
| :--- | :--- | :--- |
| `sucesso` | Boolean | `true` se a extração funcionou. |
| `loja` | String | Nome do supermercado (Ex: "Atacadão", "Mix Mateus"). |
| `metodo` | String | Origem do dado (Ex: "API Direta", "Gemini 3.1 Flash"). |
| `quantidade` | Integer | Total de itens retornados. |
| `uso_tokens` | Object | (Opcional) Telemetria de custo para I.A. |

### 2. Lista de Itens (`itens`)
| Campo | Tipo | Descrição |
| :--- | :--- | :--- |
| `produto` | String | Nome completo + marca. |
| `preco` | Number | Preço de venda numérico (Ex: 24.90). |
| `unidade` | String | Unidade de medida (Ex: "kg", "un", "l"). |
| `categoria` | String | Categoria (Ex: "Mercearia", "Hortifruti"). |
| `imagem` | String | URL da imagem do produto. |
| `validade` | String | Data até quando a oferta é válida. |

## Exemplo de Resposta (I.A. Vision)

```json
{
  "sucesso": true,
  "loja": "Assaí Atacadista",
  "metodo": "Gemini 3.1 Flash Image (Vision)",
  "quantidade": 1,
  "itens": [
    {
      "produto": "Leite Ninho 400g",
      "preco": 15.90,
      "unidade": "un",
      "categoria": "Mercearia",
      "validade": "Oferta de hoje"
    }
  ]
}
```

## Regras de Ouro
1. **Sem placeholders**: Se a imagem não existir, retorne string vazia `""`.
2. **Preços Reais**: Nunca retorne o preço como String (ex: "R$ 10"). Deve ser sempre `Number`.
3. **Filtro de Conteúdo**: O backend deve extrair APENAS produtos alimentícios. Bebidas alcoólicas e eletrônicos são filtrados na fonte.
