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

**Instalando o RubyGems**

`rvm rubygems current`

**Instalando o Rails**

`gem install rails`

**Instalando o Passenger**

`gem install passenger`

**Agora vamos ao NGYNX**

`rvmsudo passenger-install-nginx-module`

`apt-get install nginx`

`vim /etc/nginx/sites-available/default`

Altere a linha root deixando como abaixo

`root /var/www/matchDog/public`

**Clonando o MatchDog**

rodar o comando na pasta /var/www

`sudo git clone https://github.com/plinio/matchDog.git`




### Referência:
https://www.digitalocean.com/community/tutorials/how-to-install-rails-and-nginx-with-passenger-on-ubuntu