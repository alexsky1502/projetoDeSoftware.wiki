## Cenário do negócio

Trata-se de um website para um mercado de médio porte. Em um cenário onde grande empresas dominam o setor do e-commerce, uma boa parcela da população busca comércios menores e mais familiares. Nosso mercado traz a proposta de ser simples e claro ao usuário final, auxiliando os clientes a ter a mesma experiência de nossas lojas físicas no conforto de suas casas.

## Fronteiras do negócio

O sistema será usado por clientes da loja, que poderão listar e filtrar os produtos do mercado. Ao realizar uma compra, pagará usando um sistema externo que enviará a confirmação do pagamento ao nosso sistema.

Além disso, gestores do estoque poderão acessar um painel administrativo para adicionar novos itens no estoque da loja.

Os responsáveis pelo estoque acessarão um painel contendo as próximas entregas. A partir de um novo pedido, o gestor de estoque encaminhará a lista de produtos para funcionários do estoque, que então coletarão os itens e os enviaram para a equipe de entrega. A equipe de entrega acessará o painel de entrega e atualizará o estado de um pedido.

## Atividades do negócio

### Cliente
 - lista e filtra produtos no website. Pode adicionar e remover itens do carrinho
 - Após adicionar itens no carrinho, pode confirmar a compra, onde será redirecionado para um sistema externo de pagamento.
 - Após a confirmação do pagamento, poderá acompanhar o status da entrega
 - Poderá avaliar os produtos comprados de 1 a 5 estrelas, que serão vistas por outros clientes
 - Também poderá avaliar o pedido. Essa avaliação será interna e servirá para melhoria do processo de venda

### Gestor de estoque
 - Pode adicionar e remover itens do estoque (a remoção também é feita automaticamente em caso de compra)

### Equipe de estoque
 - Recebe um pedido e organiza os itens a serem entregues, encaminhando-os à equipe de entrega. Atualiza o status da entrega para

### Equipe de entrega
 - Coleta os produtos que serão entregues e realizam a entrega. Atualizam o status da entrega no painel de entrega

### Um pedido passará pelos estados
 1. Pagamento pendente
    1. Caso ocorra erro no pagamento, o pedido é cancelado e os produtos retornam ao estoque
 1. Pedido em processamento, quando a equipe responsável está organizando os itens a serem entregues
 1. Pedido em rota de entrega, quando a equipe de entrega está se locomovendo para a entrega
 1. Pedido finalizado, quando o cliente recebeu a entrega
 


## Diagrama de casos de uso

![caso-de-uso](https://github.com/alexsky1502/projetoDeSoftware/blob/main/images/4c652a7d-d66f-4921-87a1-915d55c3df22.jpeg)
![caso-de-uso](https://github.com/alexsky1502/projetoDeSoftware/blob/main/images/9cfff799-8930-4362-b4b6-b2d2b3995926.jpg)
