## Casos de uso


### Cliente

Especificação do caso de uso do cliente

Especificação do caso de uso do consumidor/cliente – Alex Se Yoon Koo 32129319

|Identificador|#cliente\_n°\_referência|
| :- | :- |
|Nome|Cliente|
|Atores|Cliente/usuário|
|<p>Sumário/</p><p>Descrição</p>|Descreve os passos que o usuário faz para se ter uma situação das compras.|
|Pré-condição|Estar cadastrado no sistema de cliente. |
|Pós-condição|Ter uma forma de pagamento válida. |
|Pontos de inclusão |Ao ser cadastrado no sistema, aparece um tutorial de como usar ele |
|Pontos de extensão |<p>Ao ser cadastrado terá a opção de cadastrar a forma de pagamento e o endereço </p><p></p>|
|Fluxo Principal|<p>1. Cliente cadastra os dados pessoais como rg, cpf e endereço</p><p></p><p>2. Cliente seleciona os produtos que deseja</p><p></p><p>3. Cliente confirma os produtos </p><p></p><p>4. Cliente confirma o endereço</p><p></p><p>5. Cliente seleciona a forma de pagamento </p><p></p><p>6. Cliente recebe o recibo via e-mail com um link para acompanhar o seu pedido</p><p></p><p>7. Ao receber o pedido o cliente seleciona se quiser a opção de avaliar a entrega</p>|
|Fluxos Alternativos|<p>1. O cliente se cadastra no site </p><p></p><p>2. Cliente seleciona os produtos que deseja-> 2.1 caso não queira eliminar um produto aperta a opção da lixeira e elimina</p><p></p><p>3. Cliente confirma os produtos </p><p></p><p>4. Cliente confirma ou altera o endereço </p><p></p><p>5. O cliente consegue selecionar qual a forma de pagamento vai fazer </p><p></p><p>6. O pagamento ao ser confirmado, envia-se o recibo e o link de acompanhamento via e-mail -> 6.1 caso queira cancelar o pedido envia-se uma solicitação de cancelamento</p><p></p><p>7. O cliente recebe o produto, e tem a opção de avaliar a entrega e o serviço da empresa </p>|
|Fluxos de Exceção|<p>1. O cliente ao não conseguir se cadastrar não irá proceder para os próximos passos</p><p></p><p>2. Cliente seleciona os produtos que deseja-> 2.1 caso selecionar algo indisponível, aparece um alerta “indisponível”</p><p></p><p>3. Cliente confirma os produtos</p><p></p><p>4. Cliente altera ou confirma o endereço</p><p></p><p>5. O cliente ao não ter uma forma de pagamento, cadastra a sua nova forma de pagamento -> 5.1 caso o pagamento não seja aprovado, os pedidos são cancelados e se pede uma nova forma de pagamento</p><p></p><p>6. O pagamento ao ser confirmado, envia-se o recibo e o link de acompanhamento via e-mail</p><p></p><p>7. Caso o cliente não receba o produto, solicita-se o reembolso ou o adiamento dos produtos, sendo essas a opção do cliente -> 7.1 reembolso 7.2 adiamento do produto</p>|

### Transportador

Especificação do caso de uso do transportador.

|Identificador|#Transportadora Nº Referência|
| :- | :- |
|Nome|Transportador|
|Atores|Administrador/Transportador/Cliente|
|<p>Sumário/</p><p>Descrição</p>|O transportador busca o produto do ecommerce e o entrega ao cliente. |
|Pré-condição|Estar em contrato fechado com o mercado ecommerce.|
|Pós-condição|Manter fidelidade de negócios.|
|Pontos de inclusão |Ao fechar contrato, ter o assunto sobre as comissões pelo serviço já negociado.|
|Pontos de extensão |<p>Terá as informações dos endereços de todos os clientes que são usuários do ecommerce para concluir os serviços de entrega.</p><p></p>|
|Fluxo Principal|<p>1\. Transportador é informado que há produtos a ser entregue.</p><p></p><p>2\. Transportador busca o pedido no estoque dos produtos de ecommerce.</p><p></p><p>3\. Administrador informa ao transportador o endereço a ser entregue o pedido.</p><p></p><p>4\. Transportador envia ao cliente mensagens ou email sobre o horário e data de chegada do pedido. </p><p></p><p>5\. Transportador entrega o pedido.</p><p></p><p>6\. Transportador avisa entrega finalizada ao cliente e ao administrador do mercado.</p><p></p><p>7\. Transportador é avaliado pelo cliente.</p>|
|Fluxos Alternativos|<p>1\. Se o cliente cancelar o pedido e pedir reembolso, o transportador devolve o produto ao estoque do mercado.</p><p></p><p>2\. Transportador atualiza o status de entrega toda vez que algum evento ocorre.</p><p></p><p>3\. Transportador pode ou não se cadastrar em um app de rastreio para cliente acompanhar. </p>|
|Fluxos de Exceção|<p>1\. Caso o transportador sofra algum acidente e fique impossibilitado de continuar a entrega, a empresa envia um outro transportador e avisa o cliente o atraso da chegada do pedido.</p><p></p><p>2\. Quando, por algum caso qualquer, o produto de entrega for danificado durante a entrega, o transportador se responsabiliza pelos prejuízos.</p><p></p><p>3\. Transportador é reavaliado pela empresa quando houver alguma reclamação do cliente sobre a entrega do pedido.</p>|



### Administrador do estoque

|Identificador|#id\_administrador|
| :- | :- |
|Nome|Administração de estoque|
|Atores|Administrador|
|<p>Sumário/</p><p>Descrição</p>|O administrador do estoque adiciona ou remove itens do estoque da loja |
|Pré-condição|Ter se autenticado como administrador e possuir as permissões necessárias|
|Pós-condição|Manter o funcionamento do estoque|
|Pontos de inclusão |-|
|Pontos de extensão |Autenticação no sistema|
|Fluxo Principal|<p>1\. Administrador se autentica no sistema</p><p></p><p>2\. Administrador verifica o nível do estoque do produto</p><p></p><p>3\. Administrador abre painel para atualizar estoque</p><p></p><p>4\. Administrador informa ID do produto, quantidade e valor</p><p></p><p>5\. Administrador confirma a ação</p><p></p><p>6\. Estoque é atualizado com sucesso</p>|
|Fluxos Alternativos|<p>1\. Administrador se autentica no sistema</p><p></p><p>2\. Administrador verifica o nível do estoque do produto</p><p></p><p>3\. O produto já está no estoque desejado, nada a fazer</p><p></p>|
|Fluxos de Exceção|<p>1\. Administrador tenta se autenticar no sistema</p><p></p><p>2\. Credenciais inválidas, autenticação é cancelada</p><p></p><p>Ou</p><p></p><p>1\. Administrador se autentica no sistema</p><p></p><p>2\. Administrador verifica o nível do estoque do produto</p><p></p><p>3\. Administrador abre painel para atualizar estoque</p><p></p><p>4\. Administrador informa ID do produto, quantidade e valor</p><p></p><p>5\. Administrador confirma a ação</p><p></p><p>6\. Estoque já está no nível máximo</p><p></p><p>7\. Administrador recebe mensagem de erro e operação é cancelada</p><p></p><p> </p>|

