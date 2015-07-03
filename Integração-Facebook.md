Os passos a seguir mostram como integrar a App do Facebook para autenticar no MatchDog:

Utiliza a biblioteca [Omniauth-facebook](https://rubygems.org/gems/omniauth-facebook/versions/2.0.1), os passos realizados para integração estão nas referências, não precisa a instalação e configuração, pois já está feita no projeto

1. Seguir o guia de criação de App no Facebook

2. Alterar o arquivo "config/initializers/omniauth.rb"

    Rails.application.config.middleware.use OmniAuth::Builder do
        provider :facebook, ID_DO_APP_DO_FACEBOOK, "APP_SECRET_DO_APP_DO_FACEBOOK"
    end

3. Alterar a id nos arquivos "app/views/layouts/initial[application].html.erb" para funcionar o curtir e compartilhar

    window.fbAsyncInit = function() {
       FB.init({
         appId      : 'ID_DO_APP_DO_FACEBOOK',
         xfbml      : true,
         version    : 'v2.3'
       });
    };

4. Todos os demais passos já estão configurados seguindo o tutorial, porém como sugerido nele, o usuário seria a entidade Users, no nosso caso os atributos estão todos em dono.


Execute na sua maquina:
export FACEBOOK_KEY="1457763167857137"
export config:set FACEBOOK_SECRET="d7381dce92f83b67e2d617b3522c08e5"

Se necessário vá em developers.facebook.com, Acesse o App e no Menu Configurações altere o valor de 'Site url'

Referência:

* http://agelber.com/blog/adding-facebook-auth-to-rails/
* http://stackoverflow.com/questions/25399414/rails-4-1-5-omniauth-strong-parameters