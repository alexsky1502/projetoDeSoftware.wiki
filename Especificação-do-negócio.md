## Casos de uso


### Cliente


### Transportador

[especificação_transportador.pdf](https://github.com/alexsky1502/projetoDeSoftware/files/11073850/especificacao_transportador.pdf)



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

