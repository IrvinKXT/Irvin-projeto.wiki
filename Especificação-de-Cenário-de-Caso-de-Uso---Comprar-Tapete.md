Caso de Compra de Tapete

Nome - Comprar Tapete
Atores - Cliente(principal)
Sumário - Possibilitar que o cliente realize a compra do produto tapete
Complexidade - Alta
Pré-condições - Catálogo de tapetes disponível para o cliente
Pós-condições - Compra efetuada e aguardo até o envio do produto
Pontos de inclusão - não há
Pontos de extensão - não há

Fluxo principal:
Ações do ator                                               |    Ações do sistema
1.Cliente escolhe tapete que deseja comprar                 |    2.Sistema verifica se há estoque do produto
                                                            |    3.Sistema pede para o usuário fornecer Nome, CPF, Sexo, Endereço, e-mail, 
                                                            |     Telefone
4.Cliente preenche as informações requisitadas              |    5.Sistema verifica a validade dos campos preenchidos
                                                            |    6.Sistema pede para usuário escolher o método de pagamento (Crédito, Débito, Boleto)
7.Cliente escolhe o método                                  |    8.Sistema aguarda o pagamento durante um determinado prazo
9.Cliente efetua o pagamento                                |    10.Sistema confirma que o pagamento foi feito
                                                            |    11.Gera recibo da compra para o cliente

Fluxo alternativo - Passo 2 - Não há produto em estoque
Ações do ator                                               |    Ações do sistema
                                                            |    2.Sistema informa que não há estoque do produto no momento
                                                            |    3.Retorna o cliente para a seleção de tapetes

Fluxo alternativo - Passo 5 - As informações fornecidas são inválidas ou ficou espaço em branco
Ações do ator                                               |    Ações do sistema
                                                            |    5.Sistema informa que há campos de informação inválidos e os destaca.
                                                            |    6.Retorna para o passo 4

Fluxo alternativo - Passo 8 - Cliente não efetua o pagamento
Ações do ator                                               |    8.Pagamento não foi efetuado
                                                            |    9.Retorna para o passo 1