Sumário: Vendedor após já ter separado e despachado o produto, atualiza o status do pedido e cliente é notificado. 
Atores: Vendedor(principal). 
Complexidade: Baixa. 
Pré-Condições: Vendedor inicia atualização de status do pedido

Fluxo principal
1. Vendedor pede para o sistema o encaminhar para o status do determinado produto
2. Sistema o encaminha para o status do pedido
3. Vendedor clica para atualizar
4. Sistema libera os campos para atualização
5. Vendedor altera status do pedido para "Despachado para a entregadora"
6. Sistema atualiza status do pedido
7. Sistema notifica cliente de que o status do seu pedido foi atualizado para "Despachado para a entregadora"

Fluxo alternativo (2): Pedido inválido
a. Sistema informa que o pedido requisitado é inválido
b. Retorna ao passo 1

Fluxo alternativo (6): Status colocado é inválido
a. Sistema informa que o status colocado é inválido
b. Retorna ao passo 5

Pós-Condições: Status do pedido é atualizado e cliente é notificado disso. 
Pontos de inclusão: não há. 
Pontos de extensão: não há. 