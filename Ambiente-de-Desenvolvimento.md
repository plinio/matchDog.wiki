* Fazer uma conta no [Cloud9](https://c9.io/)
* No canto esquerdo clicar no projeto plinio/MatchDog
* Clicar em CLONE TO EDIT
* Na janela que se abre escolher Custom e clicar em CREATE
* Escolher um nome para a workspace e clicar em CONTINUE
* Após criado o workspace, clicar sobre ele
* Na janela que se abre clicar em START EDITING

* Ainda no terminal digitar bundle install para baixar as dependências do projeto

* Digite rake db:drop db:migrate db:seed para implantar o banco

* Para configurar a integração com Facebook use [este manual](Integração-Facebook)

* Para rodar o servidor embutido digite no terminal rails s -p $PORT -b $IP
