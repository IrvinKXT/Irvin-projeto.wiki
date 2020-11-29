Sumário: Cliente usa o sistema para fazer a compra de tapete(s). 
Ator: Cliente. 

Complexidade: Alta. 

Pré-Condições: Cliente acessa o sistema para buscar o produto desejado. 

-------------------------------------------------------------------------------

Fluxo Principal
1. Cliente busca o(s) tapete(s) que deseja por meio da barra de pesquisa e/ou os filtros disponíveis
2. Sistema retorna todos os tapetes que atendem ao que foi buscado
3. Cliente escolhe o(s) tapete(s) que deseja clicando em "+ carrinho"
4. Sistema adiciona cada produto selecionado pelo cliente ao carrinho
5. Cliente clica em "carrinho" para visualizar o carrinho com os produtos adicionados
6. Sistema mostra todos os produtos armazenados no carrinho
7. Cliente clica em "confirmar compra" para fazer o pedido
8. Sistema armazena as informações dos produtos pedidos e o valor total e em seguida pede informações do cliente (Nome, Sexo, e-mail, telefone, endereço, CPF)
9. Cliente preenche as lacunas com as informações requisitadas
10. Sistema avalia as informações recolhidas
11. Sistema armazena as informações recolhidas
12. Sistema pede para cliente escolher um método de pagamento (Débito, Crédito)
13. Cliente escolhe um método de pagamento
14. Sistema armazena o método de pagamento escolhido e pede para cliente preencher os dados do método de pagamento escolhido (número do cartão, senha)
15. Cliente preenche os dados requisitados
16. Sistema avalia as informações recolhidas
17. Sistema usa os dados recolhidos do método de pagamento para de fato cobrar o cliente por meio do banco do cartão informado e, assim, efetuar o pagamento
18. Sistema reconhece que foi feito o pagamento e retorna o recibo da compra para o cliente
19. Sistema atualiza status do pedido para aguardando aprovação do vendedor e envia-lhe uma notificação da compra

---------------------------------------------------------------------------------------------------------------------

Fluxo alternativo (2): Não há produtos relacionados ao que foi pesquisado

a. Sistema informa que não nenhum produto que bate com que foi digitado pelo cliente na pesquisa

b. Retorna para o passo 1

----------------------------------------------------------------------------------------------------------------------

Fluxo alternativo (4): Não há estoque daquele produto para ser adicionado ao carrinho

a. Sistema informa ao cliente que não há estoque daquele produto

b. Retorna ao passo 3

-----------------------------------------------------------------------------------------------------------------------

Fluxo alternativo (10): Uma ou mais informações recolhidas são inválidas ou estão em branco

a. Sistema informa cliente que há espaços preenchidos de forma inválida e os destaca

b. Retorna para o passo 9

-----------------------------------------------------------------------------------------------------------------------

Fluxo alternativo(16): Uma ou mais informações recolhidas do método de pagamento são inválidas ou estão em branco
a. Sistema informa cliente que há informações inválidas ou em branco e as destaca

b. Retorna para o passo 15

-----------------------------------------------------------------------------------------------------------------------

Fluxo alternativo (18): Erro no pagamento

a. Sistema informa que houve um erro no pagamento

b. Retorna para o passo 13

------------------------------------------------------------------------------------------------------------------------

Pós-Condições: Cliente recebe recibo de sua compra e aguarda as mudanças de status de seu pedido e sua entrega. 

Pontos de inclusão: não há. 

Pontos de extensão: não há. 