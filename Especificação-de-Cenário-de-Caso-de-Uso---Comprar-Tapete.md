Sumário: Cliente usa o sistema para fazer a compra de tapete(s). 
Ator: Cliente. 
Complexidade: Alta. 
Pré-Condições: Cliente acessa o sistema para buscar o produto desejado. 

Fluxo Principal
1. Cliente digita, na barra de pesquisa, o tapete que deseja comprar
2. Sistema retorna todos os tapetes que atendem ao que foi pesquisado
3. Cliente escolhe o(s) tapete(s) que deseja e clica em "incluir no carrinho"
4. Sistema adiciona cada produto selecionado pelo cliente ao carrinho
5. Cliente clica em "comprar"
6. Sistema pede informações do cliente (Nome, Sexo, e-mail, telefone, endereço, CPF)
7. Cliente preenche as lacunas com as informações requisitadas
8. Sistema avalia, aprova as informações recolhidas e as armazena junto com as informações dos produtos pedidos
9. Sistema pede para cliente escolher um método de pagamento (Débito, Crédito) e realizá-lo
10. Cliente escolhe um método de pagamento e efetua o pagamento
11. Sistema reconhece que foi feito o pagamento e retorna o recibo da compra para o cliente
12. Sistema atualiza status do pedido para aguardando aprovação do vendedor e envia-lhe uma notificação da compra

Fluxo alternativo (2): Não há produtos relacionados ao que foi pesquisado
a. Sistema informa que não nenhum produto que bate com que foi digitado pelo cliente na pesquisa
b. Retorna para o passo 1

Fluxo alternativo (4): Não há estoque daquele produto para ser adicionado ao carrinho
a. Sistema informa ao cliente que não há estoque daquele produto
b. Retorna ao passo 3

Fluxo alternativo (8): Uma ou mais informações recolhidas são inválidas ou estão em branco
a. Sistema informa cliente que há espaços preenchidos de forma inválida e os destaca
b. Retorna para o passo 7

Fluxo alternativo (11): Erro no pagamento
a. Sistema informa que houve um erro no pagamento
b. Retorna para o passo 10

Pós-Condições: Cliente recebe recibo de sua compra e aguarda as mudanças de status de seu pedido e sua entrega. 
Pontos de inclusão: não há. 
Pontos de extensão: não há. 