# Detalhamento dos Protótipos e Requisitos de Interface

## Interface de usuário - Primeira tela
### Leiaute Sugerido

> ![Primeira Tela](https://github.com/cefetmg-2022-psi-g2/wiki/blob/main/interfaces/primeiraTela.png)


### Comandos

|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
| 1 | Entrar | Leva o usuário para a tela de login. | Nenhuma.|
| 2 | Cadastrar-se | Leva o usuário para a tela de cadastro. | Nenhuma. |




## Interface de usuário - Tela de Login 

### Leiaute Sugerido

> ![Tela Login](https://github.com/cefetmg-2022-psi-g2/wiki/blob/main/interfaces/login.png)

### Campos

|#| Nome | Descrição | Valores válidos | Tipo | Restrições |
|:-:|:-|:-|:-|:-|:-|
| 1 | Usuário. | Usuário do solicitante. | Caracteres alfanuméricos. | Texto. | Campo de preenchimento obrigatório, máximo 20 caracteres, deve ser igual ao informado no cadastro. |
| 2 | Senha. | Senha do solicitante. | Caracteres alfanuméricos. | Texto. | Campo de preenchimento obrigatório, deve conter no mínimo 8 caracteres, sendo igual a informada no cadastro. |


### Comandos

|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
| 1 | Entrar. | Verifica os dados e entra no site. | O usuário deve fornecer informações válidas e existentes dentro do site. |
| 2 | Esqueci minha senha. | Envia um e-mail para recuperação de senha. | O usuário deve fornecer um e-mail válido. |
| 3 | Voltar. | Volta para a página anterior. | Nenhuma. |

## Interface de usuário - Tela de Cadastro

### Leiaute Sugerido

> ![Tela Cadastro](https://github.com/cefetmg-2022-psi-g2/wiki/blob/main/interfaces/cadastro.png)

### Campos

|#| Nome | Descrição | Valores válidos | Tipo | Restrições |
|:-:|:-|:-|:-|:-|:-|
| 1 | Usuário. | Usuário do solicitante. | Caracteres alfanuméricos. | Texto. | Campo de preenchimento obrigatório, máximo 20 caracteres. Não pode incluir: espaços, pontos e caracteres especiais. Deve ser único para cada usuário. |
| 2 | Email. | Email do Solicitante. | Caracteres alfanuméricos. | Email. | Campo de preenchimento obrigatório, deve conter todas as regras gerais para a validação de um email. |
| 3 | Data de nascimento. | Data de Nascimento do Solicitante. | Data. | Data. | Campo de preenchimento opcional, deve ser dada em números. |
| 4 | Número de telefone. | Número de telefone do solicitante. | Números. | Telefone. | Campo de preenchimento obrigatório, deve conter todas regras gerais para validação de um número de telefone. |
| 5 | Sexo. | Sexo do solicitante. | "M","F". | Valores discretos | Campo de preenchimento opcional, deve conter o sexo do usuário. |
| 6 | Senha. | Senha do solicitante. | Caracteres alfanuméricos. | Texto. | Campo de preenchimento obrigatório, deve conter no mínimo 8 caracteres, sendo obrigatório o uso de pelo menos 1 número e 1 caractere especial. |
| 7 | Confirmar Senha. | Confirma a senha inserida. | Caracteres alfanuméricos. | Texto. | Campo de preenchimento obrigatório, deve conter no mínimo 8 caracteres, sendo obrigatório o uso de pelo menos 1 número e 1 caractere especial. |

### Comandos

|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
| 1 | Cadastrar. | Verifica os dados e cria a conta do usuário. | Os dados devem ser válidos. |
| 2 | Voltar. | Leva o usuário para a página anterior. | Nenhuma. |

## Interface de usuário - Tela Inicial

### Leiaute Sugerido

> ![Tela Inicial](https://github.com/cefetmg-2022-psi-g2/wiki/blob/main/interfaces/telaInicial.png)

### Campos

|#| Nome | Descrição | Valores válidos | Tipo | Restrições |
|:-:|:-|:-|:-|:-|:-|
| 1 | Pesquisar. | Campo de pesquisa de pedidos. | Valores alfanuméricos. | Texto. | Nenhuma. |


### Comandos

|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
| 1 | Visualizar Pedido. | Leva o usuário a página de especificações do pedido. | Nenhuma. |
| 2 | Realizar um pedido. | Leva o usuário para pagina de realizar pedido. | O usuário deve estar logado. |
| 3 | Perfil | Leva o usuário para a página do perfil. | O usuário deve estar logado. |


## Interface de usuário - Especificações do Pedido

### Leiaute Sugerido

> ![Especificação do pedido](https://github.com/cefetmg-2022-psi-g2/wiki/blob/main/interfaces/especificacao.png)

### Comandos

|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
| 1 | Atender Pedido. | Faz o usuário atender o pedido. | O usuário deve estar logado. |
| 2 | Voltar. | Leva o usuário para a tela inicial. | Nenhuma. |

## Interface de usuário - Criar um Pedido

### Leiaute Sugerido

> ![Fazendo um pedido](https://github.com/cefetmg-2022-psi-g2/wiki/blob/main/interfaces/fazerPedido.png)

### Campos

|#| Nome | Descrição | Valores válidos | Tipo | Restrições |
|:-:|:-|:-|:-|:-|:-|
| 1 | Nome. | Nome do produto pedido. | Valores alfanuméricos. | Texto. | Campo obrigatório, não deve ultrapassar os 50 caracteres. |
| 2 | Campus. | Campus do solicitante. | Valores alfanuméricos. | Texto. | Campo obrigatório. |
| 3 | Prédio. | Em qual prédio o usuário está. | Valores discretos. | Valores discretos. | Campo obrigatório. |
| 4 | Complemento. | Em qual localização o usuário está. | Valores alfanuméricos. | Texto. | Campo obrigatório |
| 5 | Categoria. | Categoria do pedido. | Valores discretos. | Valores discretos. | Campo obrigatório. |
| 6 | Observações. | Observações sobre o pedido. | Valores alfanuméricos. | Texto. | Nenhuma. |

### Comandos

|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
| 1 | Fazer Pedido. | Leva o usuário a tela de especificações do pedido realizado. | O pedido deve ser aceito. |
| 2 | Voltar. | Volta para a tela inicial, sem salvar informações do pedido. | Sem restrições. |

## Interface de usuário - Edição do Perfil

### Leiaute Sugerido

> ![Editar o perfil](https://github.com/cefetmg-2022-psi-g2/wiki/blob/main/interfaces/editarDados.png)

### Campos

|#| Nome | Descrição | Valores válidos | Tipo | Restrições |
|:-:|:-|:-|:-|:-|:-|
| 1 | Usuário. | ID do usuário. | Caracteres alfabéticos. | Texto. | O usuário não pode ser alterado. |
| 2 | Email. | Email do Usuário. | Caracteres alfanuméricos. | Email. | Campo de preenchimento opcional, deve conter todas as regras gerais para a validação de um email. |
| 3 | Data de nascimento. | Data de Nascimento do Usuário | Data. | Data. | Campo de preenchimento opcional, deve ser dada em números. |
| 4 | Número de Telefone. | Número do celular do usuário. | Números. | Número. | Campo de preenchimento opcional. |
| 5 | Sexo. | Sexo do usuário. | "M" ou "F". | Valores discretos. | Campo de preenchimento opcional, deve conter o sexo do usuário. |

### Comandos

|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
| 1 | Salvar alterações. | O usuário pode escolher salvar as mudanças em seu perfil. | Nenhuma. |
| 2 | Cancelar. | O usuário deve poder cancelar o procedimento sem salvar as mudanças. | Nenhuma. |

## Interface de usuário - Amigos

### Leiaute Sugerido

> ![Lista de amigos](https://github.com/cefetmg-2022-psi-g2/wiki/blob/main/interfaces/Amigos.png)

### Campos

|#| Nome | Descrição | Valores válidos | Tipo | Restrições |
|:-:|:-|:-|:-|:-|:-|
| 1 | Campo de pesquisa. | Campo para pesquisar amigos pelo nome de usuário. | Caracteres alfanuméricos.  | Texto. | Campo de preenchimento opcional. |


### Comandos

|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
| 1 | Adicionar amigo. | O usuário pode escolher adicionar um amigo por seu nome de usuário. | É necessário preencher o campo de pesquisa. |
| 2 | Excluir amigo. | O usuário pode cancelar sua relação de amizade com outro usuário. | Os usuários devem ser amigos. |



## Interface de usuário - Avaliação de Experiência

### Leiaute Sugerido

> ![Avaliação Experiência](https://github.com/cefetmg-2022-psi-g2/wiki/blob/main/interfaces/experiencia.png)

### Campos

|#| Nome | Descrição | Valores válidos | Tipo | Restrições |
|:-:|:-|:-|:-|:-|:-|
| 1 | Avaliação. | Nota que o usuário dá para sua experiência. | Valores discretos. | Valores discretos. | Nenhuma. |
| 2 | Descrição. | Caso a nota seja baixa, o usuário deve explicar o motivo. | Caracteres alfanuméricos.  | Texto. |Campo de preenchimento obrigatório. |


### Comandos

|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
| 1 | Enviar avaliação. | A avaliação sobre a experiência será salva. | A avaliação deve possuir um valor válido. |
| 2 | Pular. | O usuário deve poder ignorar a avaliação. | Sem restrições. |

## Interface de usuário - Perfil

### Leiaute Sugerido

> ![Lista de amigos](https://github.com/cefetmg-2022-psi-g2/wiki/blob/main/interfaces/perfil.png)

### Comandos

|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
| 1 | Editar Dados. | Leva o usuário para a página de editar dados. | Nenhuma. |
| 2 | Amigos. | Leva o usuário para a página de amigos. | Nenhuma. |
| 3 | Desativar Conta. | Permite o usuário desativar a sua conta. | Nenhuma. |
| 4 | Confirmar Desativação de Conta. | Pergunta ao usuário se ele realmente deseja excluir a conta, caso ele selecione o comando de Desativar Conta. | O usuário deve confirmar a desativação. |

## Interface de usuário - Notificações

### Leiaute Sugerido

> ![Avaliação Experiência](https://github.com/cefetmg-2022-psi-g2/wiki/blob/main/interfaces/notificacoes.png)


### Comandos

|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
| 1 | Abrir pedido. | Permite o usuário abrir o pedido através das notificações. | Nenhuma. |
| 2 | Pedido de amizade. | Permite ao usuário aceitar ou negar um pedido de amizade. | Nenhuma. |

## Interface de usuário - Tela de Pedido

### Leiaute Sugerido

> ![Avaliação Experiência](https://github.com/cefetmg-2022-psi-g2/wiki/blob/main/interfaces/pedido.png)


### Comandos

|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
| 1 | Chat. | Abre um chat externo para o usuário negociar com o solicitante. | Nenhuma. |
| 2 | Telefone. | Permite que o usuário veja o número do solicitante para ligar para ele. | Nenhuma. |
| 3 | Finalizar Pedido. | Confirma que o pedido foi realizado. | O pedido deve ter sido realizado. |

