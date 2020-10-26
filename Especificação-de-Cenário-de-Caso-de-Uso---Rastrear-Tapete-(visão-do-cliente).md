Sumário: Cliente usa código para rastrear produto. 
Atores: Cliente, entregadora(agente externo). 
Complexidade: Baixa. 
Pré-Condições: Cliente acessa a parte de rastreamento de produto. 

Fluxo Principal
1. Cliente clica para ir ao rastreamento de pedido
2. Sistema o leva a essa parte
3. Cliente digita o código de rastreamento do produto que recebeu da entregadora
4. Sistema retorna a localização daquele produto

Fluxo alternativo (4): Código de rastreamento inválido
a. Sistema informa que o código de rastreamento informado é inválido
b. Retorna para o passo 3

Pós-Condições: Cliente se informa da localização do seu produto. 
Pontos de inclusão: não há. 
Pontos de extensão: não há.