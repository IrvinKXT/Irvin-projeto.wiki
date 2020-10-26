Sumário: Vendedor é notificado de uma venda e a aprova. 
Atores: Vendedor. 
Complexidade: Baixa
Pré-Condições: Vendedor é notificado de uma compra que aguarda sua aprovação

Fluxo Principal
1. Vendedor recebe uma notificação do sistema avisando-lhe de uma compra e clica nela
2. Sistema o leva para o status do pedido
3. Vendedor clica em aprovar compra
4. Sistema atualiza o status do pedido para "aguardando separação e despache do produto para a entregadora"
5. Sistema notifica cliente da aprovação da compra e do novo status do pedido

Fluxo alternativo (4): Vendedor não aprova compra
a. Sistema informa cliente que sua compra não foi aprovada
b. Sistema reembolsa cliente

Pós-Condições: Status do pedido atualizado para "aguardando separação e despache do produto para a entregadora". 
Pontos de inclusão: não há. 
Pontos de extensão: não há.
