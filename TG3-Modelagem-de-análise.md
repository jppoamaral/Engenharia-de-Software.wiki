## Histórico da Revisão

 Data       | Versão | Descrição                | Autor
 :--:       | :----: | :-------:                | :---:
 28/04/2022 |   1.0  | Especificação de Cenário | Thiago De oliveira Aguirre

* Regras De Negócio

 | Número | Regras de Negocio
 |:-----------:| ----
 |   R1   | Os produtos só serão enviados para as transportadoras mediante ao enfatuamento do pagamento feito pelo usuário e a validação feita pelo sistema.  | 
 | R2     | Pedidos com pagamento não validado, não serão aceitos ou em caso de falta no estoque serão cancelados. E o usuário será informado pelo e-mail cadastrado no sistema.  |
 | R3     | Para efetuar uma compra, terá que efetuar o cadastro no site. |
 | R4     | O fornecedor envia a customização que será feitas por terceiros. E depois eles enviam para as transportadoras. |

* Caso de Realizar pedido 

 | Identificador       | UC001| 
 |:----:               | :-------
 |Nome                 | Realizar pedido
 |Atores               | Cliente
 |Sumário              | Permitir que o cliente realize pedidos no sistema 
 |Complexidade         | Alta
 |Regras do Negócio    | R1, R2 e R3
 |Pré-Condição         | ter uma conta cadastrada no sistema e uma forma de pagamento 
 |Pós-Condição         |  Compra do produto registrada no sistema
 Pontos de Inclusão | Não há
 Pontos de exclusão | Não há

## Fluxo principal

![Fluxo principal](https://cdn.discordapp.com/attachments/907035663264792649/910324556248530984/unknown.png)

## Diagrama de caso de uso

![Caso de uso](https://cdn.discordapp.com/attachments/907035663264792649/969290160346910760/unknown.png)

[caso de uso](https://cdn.discordapp.com/attachments/907035663264792649/969290160346910760/unknown.png)

# Dicionário de dados
## Atores

* **Cliente:** Realiza Pedido e faz o pagamento dele;
* **Empresa:** Verifica o pagamento do produto, aprova ou não este pagamento. Se aprovado, o produto é encaminhado à transportadora.;
* **Departamento de customização :** Realiza a customização do pedido e retorna o produto para o Departamento de Vendas;


## Hierarquia de processos

 Hierarquia | Atores
 ----       | -------
 1°         | Cliente
 2°         | Departamento de vendas
 3°         | Departamento de customização

## Diagrama de Classes

![Diagrama de caso](https://cdn.discordapp.com/attachments/907035663264792649/969327902913069126/unknown.png)

[Diagrama de Classes](https://cdn.discordapp.com/attachments/907035663264792649/969327902913069126/unknown.png)

## Diagrama de Sequência dos Casos

![Diagrama de Sequência dos Casos](https://cdn.discordapp.com/attachments/907035663264792649/912543096162648074/unknown.png)

[Diagrama de Sequência dos Casos](https://cdn.discordapp.com/attachments/907035663264792649/912543096162648074/unknown.png)