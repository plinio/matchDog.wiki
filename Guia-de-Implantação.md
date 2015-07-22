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

`postgres=# \password matchdog`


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


## Colocando a máquina rodar com nginx 

** Instalando o Nginx com Passenger

`sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 561F9B9CAC40B2F7`

`sudo vim /etc/apt/sources.list.d/passenger.list`

Coloque o conteúdo dentro

`deb https://oss-binaries.phusionpassenger.com/apt/passenger trusty main`

Salve e continue

`sudo chown root: /etc/apt/sources.list.d/passenger.list`
`sudo chmod 600 /etc/apt/sources.list.d/passenger.list`

`sudo apt-get update`

`sudo apt-get install nginx-extras passenger`

`sudo nano /etc/nginx/nginx.conf`

Descomente as linhas

`passenger_root /usr/lib/ruby/vendor_ruby/phusion_passenger/locations.ini;`
`passenger_ruby /usr/bin/passenger_free_ruby;`

Salve e continue

`vim /var/www/matchDog/Gemfile`

descomente a linha

`gem 'therubyracer',  platforms: :ruby`

salve e continue

`bundle install`

`sudo vim /etc/nginx/sites-available/default`

Deixe o conteúdo de server conforme abaixo:

    server {
        listen 80 default_server;
        #listen [::]:80 default_server;
        server_name URL_DA_MAQUINA_NA_AMAZON;
        passenger_enabled on;
        passenger_app_env development;
        root /var/www/matchDog/public;
    }

Salve e restart

`sudo /etc/init.d/nginx restart`


Está rodando em 

http://ec2-54-69-107-109.us-west-2.compute.amazonaws.com 

(mas sem a integração do login do Facebook)

### Referência:
https://gorails.com/setup/ubuntu/14.10

https://www.digitalocean.com/community/tutorials/how-to-deploy-a-rails-app-with-passenger-and-nginx-on-ubuntu-14-04

https://www.phusionpassenger.com/documentation/Users%20guide%20Nginx.html#_deploying_to_a_virtual_host_8217_s_root