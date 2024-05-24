![modelo de dominio drawio](https://github.com/RoCanavesso/ESC-GAMES/assets/99855775/284d09f3-7cd1-47e8-a537-547133ec6524)


| Classe  | Descrição |
| ------------- | ------------- |
| Conta | A classe Conta é responsável por armazenar as informações relacionadas ao e-mail e senha do Treinador/Aluno. A Conta possui Treinador/Aluno;  |
| Treinador | A classe Treinador é responsável por armazenar o usuário, experiência e e-mail de cada usuário. O Treinador desenvolve anúncios. O Treinador possui Conta;  |
| Aluno |  A classe Aluno é responsável por armazenar o usuário e e-mail de cada usuário. O Aluno visualiza anúncios. O Aluno possui Conta;|
| Anúncio |  A classe Anúncio é responsável por armazenar o título, jogo, descrição e a faixa de preço de cada anúncio. O Anúncio é desenvolvido pelo Treinador; O Anúncio é visualizado pelo aluno;  |
| Negociação | A classe Negociação é responsável por armazenar o valor, aula, data e horário de cada aula. A Negociação contém anúncios. A Negociação é paga em formas de Pagamento; |
| Pagamento | A classe Pagamento é responsável por armazenar as informações relacionadas ao método de pagamento que será utilizado pelo Aluno. O Pagamento é pago em Negociação; |
| Avaliação | A classe Avaliação é responsável por armazenar as informações relacionadas ao feedback do Treinador/Aluno em relação as aulas. A Avaliação pode ser realizada após Negociação.  |
