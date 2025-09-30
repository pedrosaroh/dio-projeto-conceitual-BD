# dio-projeto-conceitual-BD
Projeto conceitual de um Banco de Dados para E-commerce usando My SQL Workbench

# Projeto Conceitual de E-commerce :computer:

## Narrativa :page_with_curl:

Uma plataforma de E-commerce, com vendas próprias e de vendedores terceirizados, atendendo a clientes tanto Pessoa Física quanto Pessoa Jurídica.

### Contexto 
- O projeto inclui Clientes, Fornecedores, Pedidos, Produtos e Estoque;
- **Produtos:** são vendidos em uma única plataforma, porém podem ter vendedores distintos. Cada produto possui um fornecedor. Um ou mais produtos podem compor um pedido;
- **Clientes:** podem ser PF/PJ. Seu endereço determinará o valor de frete. Um cliente pode comprar mais de um pedido. Tem período de carência para devolução do produto.
- **Pedidos:** são criados por Clientes, com informações de compra, endereço e status de entrega. Um ou mais produtos podem compor o pedido. O pedido pode ser cancelado.

### Pontos considerados
- Um cliente pode ser PF ou PJ, mas não ambos;
- Um cliente pode fazer 1 ou mais pedidos;
- Cada pedido pode conter 1 ou mais produtos;
- O produto pode estar em 1 ou vários estoques, e os estoques podem conter vários produtos;
- Cada produto possui apenas 1 fornecedor, mas cada fornecedor pode fornecer vários produtos;
- Os vendedores podem ter vários produtos e os produtos não são exclusivos de um vendedor;
- Cada pedido pode ser pago por um cartão cadastrado pelo cliente;
- O cliente pode cadastrar mais de 1 cartão, assim como 1 cartão pode constar no cadastro de mais de 1 cliente;
- A entrega possui status 'Em rota', 'Entregue' e 'Não entregue' e código de rastreio.

### Melhoramentos futuros
- Gatilho de entrega quando status do pedido estiver como 'Pago';
- Em caso de desistência ou cancelamento, realizar estorno;
- Configurar mais de uma forma de pagamento.
