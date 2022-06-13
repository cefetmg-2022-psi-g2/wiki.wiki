# Detalhamento dos Requisitos Funcionais

## Diagrama de Casos de Uso (Diagrama de Contexto)
> ![Diagrama Casos de Uso](https://github.com/cefetmg-2022-psi-g2/wiki/blob/main/Diagrama Casos de Uso QG.drawio.png)

## Descrição em Alto Nível dos Casos de Uso
#| Código e Nome | Descrição |
|:-:|:-|:-|
| 1 | CSU01 - Cadastro | Este caso de uso corresponde ao processo de criação de conta no aplicativo. |
| 2 | CSU02 - Login | Este caso de uso corresponde ao processo de login na conta do usuário no aplicativo. |
| 3 | CSU03 - Pedido de Empréstimo | Este caso de uso corresponde ao processo de solicitar o empréstimo de algum item para o usuário. |
| 4 | CSU04 - Atender Pedido | Este caso de uso corresponde ao processo de atender um determinado pedido, no qual um usuário se dispõe a emprestar algum item. |
| 5 | CSU05 - Abrir chat externo | Este caso de uso corresponde ao processo de o aplicativo redirecionar o solicitante e o fornecedor para um chat em um aplicativo externo. |
| 6 | CSU06 - Adicionar Amigo | Este caso de uso corresponde à função de amigos, e permite adicionar novos usuários para essa lista. |

## Detalhamento Essencial do Caso de uso CSU01 - Cadastro
> Precondições: Sem Precondições

> Fluxo normal:
> 1. O usuário acessa a tela de cadastro.
> 2. O usuário deve inserir os dados necessários para o cadastro.
> 3. O cadastro deve ser validado.
> 4. O usuário é enviado para a página de login.

> Extensões:

> 2a. Se o dado tiver algum caractere errado, solicitar novamente.

> 3a. Se houver algum campo com algum erro, marcá-lo e solicitar os dados do campo.

> 3b. Se houver algum erro durante a validação, solicite os dados novamente.

## Detalhamento Essencial do Caso de uso CSU02 - Login
> Precondições: O usuário deve possuir uma conta.

> Fluxo normal:
> 1. O usuário acessa a tela de login.
> 2. O usuário deve inserir o email e a senha.
> 3. Os dados devem ser validados.
> 4. O usuário realiza o login e acessa a tela principal.

> Extensões:

> 2a. Se a senha ou o email estiver errado, solicitar novamente.

> 3a. Se houver algum campo com algum erro, marcá-lo e solicitar os dados do campo.

> 3b. Se houver algum erro durante a validação, voltar para a tela de inserir dados.

## Detalhamento Essencial do Caso de uso CSU03 - Pedido de Empréstimo
> Precondições: O usuário deve estar logado no sistema.

> Fluxo normal:
> 1. O Solicitante deve clicar no botão de criar pedido.
> 2. O Solicitante deve informar o nome do item.
> 3. O Solicitante deve escolher um Campus dentro de uma lista.
> 4. O Solicitante deve escolher um prédio dentro de uma lista.
> 5. O Solicitante deve informar um complemento sobre a localização.
> 6. O Solicitante deve escolher uma categoria do item dentro de uma lista.
> 7. O Solicitante deve informar observações extra sobre o pedido.
> 8. O Solicitante deve enviar o pedido.

> Extensões:

> 8a. Caso os campos de preenchimento obrigatório (nome, prédio, campus,
complemento, categoria)
estejam vazios, devem ser destacados e o pedido não será enviado.

## Detalhamento Essencial do Caso de uso CSU04 - Atender Pedido
> Precondições: O usuário deve estar logado no sistema.

> Fluxo normal:
> 1. O fornecedor deve ser autenticado.
> 2. O fornecedor clica em algum pedido que queira atender dentro da tela inicial.
> 3. O fornecedor é redirecionado para uma tela com as especificações do pedido.
> 4. O fornecedor clica em atender pedido.
> 5. O sistema confirma o empréstimo e abre a tela para acompanhar o pedido.

> Extensões: 

> 2a. Se o fornecedor não encontrar algo que queira atender, pode utilizar o filtro.

> 4a. Se o fornecedor não quiser fazer o empréstimo, pode retornar para a página inicial. 

> 5a. Se o fornecedor quiser, ele pode, após aceitar, voltar para a tela inicial e fazer novos empréstimos.

## Detalhamento Essencial do Caso de uso CSU05 - Abrir Chat Externo
> Precondições: O usuário deve estar logado e deve existir um pedido em aberto pelo mesmo.

> Fluxo normal:
> 1. O usuário abre o aplicativo.
> 2. O usuário clica no botão de notificações.
> 3. O usuário clica no pedido ativo na seção de pedidos ativos.
> 4. O usuário clica em acompanhar pedido.
> 5. O usuário clica no ícone do WhatsApp e abre o app externo.

> Extensões:

> 5a. Caso haja algum erro na hora de abrir o aplicativo externo, o sistema informará o usuário.

## Detalhamento Essencial do Caso de uso CSU06 - Adicionar Amigo
> Precondições: O usuário deve estar logado no sistema.

> Fluxo normal: 
> 1. O usuário abre o aplicativo.
> 2. O usuário clica no botão de lista de amigos na tela inicial.
> 3. O usuário clica em um botão para copiar seu link de amizade e mandar para a pessoa que deseja adicionar.

> Extensões: 

> 2a. Caso o usuário não esteja logado em uma conta, o aplicativo irá o transferir para a tela de login.

