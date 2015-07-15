Optamos por rodar a aplicação com Ubuntu Server 14.04. Sendo assim este manual é para esta plataforma.

**Instalando o curl**

`sudo apt-get install curl`

**Instalando o Ruby Version Manage**

`command curl -sSL https://rvm.io/mpapis.asc | gpg --import -`
`curl -L get.rvm.io | bash -s stable`

**Carregando o RVM**

`source ~/.rvm/scripts/rvm`

**Instalar dependências do RVM**

`rvm requirements`

**Instalando a versão correta do Ruby**

`rvm install 2.2.1`

**Configurando a versão padrão**

`rvm use 2.2.1 --default`

****


### Referência:
https://www.digitalocean.com/community/tutorials/how-to-install-rails-and-nginx-with-passenger-on-ubuntu