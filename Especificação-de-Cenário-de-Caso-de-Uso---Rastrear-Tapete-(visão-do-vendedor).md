Sumário: Vendedor usa código para rastrear produto
Atores: Vendedor(principal), entregadora(agente externo)
Complexidade: Baixa
Pré-Condições: Vendedor acessa a parte de rastreamento de produto

Fluxo Principal
1. Vendedor clica para ir ao rastreamento de pedido
2. Sistema o leva a essa parte
3. Vendedor digita o código de rastreamento do produto que recebeu da entregadora
4. Sistema retorna a localização daquele produto

Fluxo alternativo (4): Código de rastreamento inválido
a. Sistema informa que o código de rastreamento informado é inválido
b. Retorna para o passo 3

Pós-Condições: Vendedor se informa da localização do produto. 
Pontos de inclusão: não há. 
Pontos de extensão: não há.