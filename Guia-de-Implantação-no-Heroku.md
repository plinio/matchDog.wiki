_ Os comandos devem ser executados no terminal da IDE do C9 ou da máquina local usando o Toolbelt. Sempre na pasta do projeto.

1. Criando a máquina:

    heroku create nomeDaMaquina
    
Ao invez desse create, nO meu funcionou colocando as seguintes linhas no .git/config

    [remote "heroku"]

       url = https://git.heroku.com/matchdog.git

       fetch = +refs/heads/*:refs/remotes/heroku/*

2. Subindo os códigos:

    git push heroku master

3. Alimentando o banco de dados

   rake db:migrate

   rake db:seed

Feito isso a máquina deve estar pronta para funcionar.


Manual para commitar como colaborador na máquina
https://devcenter.heroku.com/articles/collab