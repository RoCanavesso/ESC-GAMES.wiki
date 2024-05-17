# UC-01 Realizar Cadastro

| Identificação  | UC-01 Realizar Cadastro  |
| ------------- | ------------- |
| Função  | Realizar o cadastro no Sistema  |
| Atores | Treinador e aluno  |
| Pré-condição | Não tem pré-condição  |
| Pós-condição | Armazenar os dados pessoais do treinador e aluno, concedendo a conta criada o acesso ao aplicativo |
| Fluxo Principal | 1 - O treinador e o aluno solicitam o cadastro no aplicativo <br> 2 - O Sistema requisita os dados do treinador e aluno (Nome, e-mail e senha) <br> 3 - O treinador e o aluno inserem as informações requisitadas <br> 4 - O Sistema valida e armazena os dados do treinador e aluno <br> 5 - O Sistema envia uma solicitação de verificação no e-mail do treinador e aluno <br> 6 - O treinador e o aluno verificam a solicitação no e-mail <br> 7 - O Sistema recebe a resposta da verificação e autoriza o uso da conta
| Fluxo Alternativo | 3a1.1. O treinador e o aluno informam os dados a partir da conta Google <br> 3a1.2. Retorna ao passo 4 do Fluxo Principal |
| Fluxo Exceção | Não tem fluxo exceção  |


# UC-02 Logar

| Identificação  | UC-02 Logar |
| ------------- | ------------- |
| Função  | Conceder acesso da conta do cliente no aplicativo  |
| Atores | Treinador e aluno  |
| Pré-condição | Não tem pré-condição  |
| Pós-condição | O treinador e o aluno tem acesso aos dados pessoais  |
| Fluxo Principal | 1 - O treinador e o aluno acessam a página de login do aplicativo <br> 2 - O Sistema informa as opções de acesso <br> 3 - O treinador e o aluno informam o e-mail e a senha <br> 4 - O Sistema verifica as credenciais apresentadas e concede o acesso ao treinador e ao aluno |
| Fluxo Alternativo | 3a1.1. O treinador e o aluno acessam a área de cadastro <br> 3a1.2. Extensão para o caso de uso UC-01 Realizar Cadastro <br> 3a1.3. Retornar ao passo 3 do Fluxo Principal <br> 3a2.1. O treinador e o aluno acessam a conta com a própria conta Google <br> 3a2.2. Retornar ao passo 4 do Fluxo Principal |
| Fluxo Exceção | Não tem fluxo exceção  |


# UC-03 Publicar o anúncio 

| Identificação  | UC-03 Publicar o anúncio |
| ------------- | ------------- |
| Função  | Permitir que o treinador publique um anuncio de treino de um jogo na plataforma  |
| Atores | Treinador |
| Pré-condição | É necessário possuir um cadastro na ESC-Games como treinador e estar logado a essa conta (UC-01 & UC-02)  |
| Pós-condição | Não tem pós-condição  |
| Fluxo Principal | 1 - O treinador abre a aba de publicar anúncios <br> 2 - O sistema mostra o formulário da publicação do anuncio <br> 3 - O treinador preenche o formulário com o jogo que quer ensinar e uma descrição do anuncio <br> 4 - O treinador publica o anuncio <br> 5 - O sistema publica o anuncio para os alunos verem <br> 6 - O sistema atualiza os anúncios recentes do treinador |
| Fluxo Alternativo | Não tem fluxo alternativo |
| Fluxo Exceção | 1 - O treinador abre a aba de publicar o anuncio <br> 2 - O sistema mostra o formulário de publicação de anuncio <br> 3 - O treinador não preenche nenhum dos formulários <br> 4 - O treinador publica o anuncio <br> 5 - O sistema informa um erro e pede que o treinador preencha o formulário |

# UC-04 Visualizar anúncio

| Identificação  | UC-04 Visualizar anúncio  |
| ------------- | ------------- |
| Função  | Os atores visualizam o anúncio já publicados  |
| Atores | Treinador e aluno  |
| Pré-condição | O treinador cria um anúncio  |
| Pós-condição | O treinador e o aluno irão negociar as aulas  |
| Fluxo Principal | 1 - O treinador e o aluno entram no seu perfil criado na plataforma <br> 2 - O treinador e o aluno abrem a página de visualização de anúncio <br> 3 - Os anúncios pendentes, em andamento e publicados são disponibilizados ao treinador e ao aluno | 
| Fluxo Alternativo | Não tem fluxo alternativo  |
| Fluxo Exceção | Não tem fluxo exceção  |

# UC-05 Negociar as aulas 

| Identificação  | UC-05 Negociar as aulas  |
| ------------- | ------------- |
| Função  | Os atores entram em um chat para negociar as aulas, preço, data e horário  |
| Atores | Treinador e aluno  |
| Pré-condição | O aluno tem que achar um anúncio (no UC-04) de aula desejada  |
| Pós-condição | Após negociar as aulas o aluno irá realizar o pagamento  |
| Fluxo Principal | 1 - Aluno escolhe um anúncio <br> 2 - Plataforma do ESC-GAMES cria um chat para que o aluno e o treinador possam negociar as aulas <br> 3 - O aluno e o professor terão um ícone na página inicial de chat <br> 4 - Ao clicarem no ícone aparecerá todos seus contatos |
| Fluxo Alternativo | Não tem fluxo alternativo  |
| Fluxo Exceção | Caso os clientes não entrem em acordo com a negociação da aula, a aula será cancelada  |

# UC-06 Realizar pagamento 

| Identificação  | UC-06 Realizar pagamento  |
| ------------- | ------------- |
| Função  | Aluno paga treinador para ter acesso as aulas  |
| Atores | Aluno  |
| Pré-condição | Aluno e treinador terem negociado o preço das aulas  |
| Pós-condição | Não tem pós-condição  |
| Fluxo Principal | 1 - Após a negociação da aula, o sistema disponibiliza a tela de pagamento para o aluno <br> 2 - O Aluno deverá escolher uma das 4 opções de pagamento (cartão de crédito/débito, pix ou boleto) |
| Fluxo Alternativo | Não tem fluxo alternativo  |
| Fluxo Exceção | 1 - O site mostra a aba de pagamento ao aluno <br> 2 - O aluno escolhe a forma de pagamento <br> 3 - O aluno não preenche o formulário de pagamento <br> 4 - O aluno clica no botão de realizar pagamento <br> 5 - O site informa um erro e avisa ao aluno que os dados de pagamento não foram inseridos no formulário |


# UC-07 Avaliar 

| Identificação  | UC-07 Avaliar  |
| ------------- | ------------- |
| Função  | O treinador e o aluno poderão avaliar a experiência que tiveram das aulas  |
| Atores | Treinador e aluno  |
| Pré-condição | Não tem pós-condição  |
| Pós-condição | Após término das aulas, usuários farão as avaliações  |
| Fluxo Principal | 1 - Após o o final das aulas, o sistema abrirá uma janela na tela do usuário (treinador e aluno) mostrando quantas estrelas de avaliação o usuário gostaria de dar. <br> 2 - O aluno informa a qualidade da aula e do treinador, comentando e indicando a qualidade de ruim (1 estrela) a perfeito (4 estrelas) <br> 3 - O treinador informa a qualidade da aula e comportamento do aluno, comentando e indicando a qualidade de ruim (1 estrela) a perfeito (4 estrelas) <br> 4 - Após avaliar, o usuário deve clicar no botão de enviar avaliação |
| Fluxo Alternativo | Não tem fluxo alternativo  |
| Fluxo Exceção | Não tem fluxo exceção  |