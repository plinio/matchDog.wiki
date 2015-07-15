Optamos por rodar a aplicação com Ubuntu Server 14.04. Sendo assim este manual é para esta plataforma.

**Instalando pacotes e configurando o Ruby**

`sudo apt-get update`

`sudo apt-get install git-core curl zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev python-software-properties libffi-dev`

`sudo apt-get install libgdbm-dev libncurses5-dev automake libtool bison libffi-dev`

`curl -L https://get.rvm.io | bash -s stable`

`source ~/.rvm/scripts/rvm`

`rvm install 2.2.1`

`rvm use 2.2.1 --default`

`ruby -v`



**Instalando node**

`sudo add-apt-repository ppa:chris-lea/node.js`

`sudo apt-get update`

`sudo apt-get install nodejs`


**Instalando rails**

gem install rails -v 4.2.1

**Instalando Postgres**
`sudo sh -c "echo 'deb http://apt.postgresql.org/pub/repos/apt/ precise-pgdg main' > /etc/apt/sources.list.d/pgdg.list"`

`wget --quiet -O - http://apt.postgresql.org/pub/repos/apt/ACCC4CF8.asc | sudo apt-key add -`

`sudo apt-get update`

`sudo apt-get install postgresql-common`

`sudo apt-get install postgresql-9.3 libpq-dev`

`sudo -u postgres createuser matchdog -s`

`sudo -u postgres psql`

`postgres=# \password chris`


**Baixando MatchDog**

`mkdir /var/www`

`cd /var/www`

`sudo git clone https://github.com/plinio/matchDog.git`

`bundle install`

**Rodando o banco**

`rake db:migrate db:seed`


**Testando Rails**

`rails s -p AQUI_VAI_O_IP`


Acesse a URL http://SEU-IP:3000 para testar







### Referência:
https://gorails.com/setup/ubuntu/14.10