Como usuario normal:
git clone https://github.com/rbenv/rbenv.git ~/.rbenv
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(rbenv init -)"' >> ~/.bashrc
exec $SHELL

git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bashrc
exec $SHELL

git clone https://github.com/rbenv/rbenv-gem-rehash.git ~/.rbenv/plugins/rbenv-gem-rehash

rbenv install 2.2.3
rbenv global 2.2.3

gem install bundler

(fuente: https://gorails.com/setup/ubuntu/14.04)

git clone https://github.com/datauy/discourse.git

cd discurse

bundle
bundle install

redis-server (si no se está ejecutando ya)
psql: alter role <user> SUPERUSER;
Necesario para que pueda ejecutar scripts en db

bundle exec rake db:create db:migrate db:test:prepare

Para Ubuntu 12.04.5 LTS
sudo apt-get update && sudo apt-get upgrade


**Configurar discourse para usar el postfix local**

- Dentro del proyecto, editar los archivos: config/environments/development.rb y config/environments/profile.rb. 

En ambos modificar la línea que dice: 

config.action_mailer.smtp_settings = { address: "localhost", port: 25 }

por

config.action_mailer.smtp_settings = { address: "localhost", port: 25, authentication: "none", enable_start_tls: false, openssl_verify_mode: "none" }


**Para ejecutar discourse:**

- Primero configuramos apache. Se deben instalar los mods: mod-duby y mod-proxy

- Luego crear un sitio con la siguiente configuración: https://github.com/datauy/discourse/wiki/Archivo-de-configuraci%C3%B3n-de-sitio-apache

- Después se corre en el puerto 3000 con el rails server daemonizado

bundle exec rails server -d



**Para correr sidekiq (herramienta que procesa los emails y otras tareas):**

- Primero hay que actualizar redis-server porque la versión instalada no es compatible con sidekiq

sudo add-apt-repository ppa:chris-lea/redis-server

sudo apt-get update

sudo apt-get install redis-server

- Después ejecutar sidekiq para que corra como servicio demonizado

bundle exec sidekiq -q critical -q low -q default -v -L ./log/sidekiq.log -d

(discourse trabaja con las colas: critical, low y default)



**Cola de trabajos y panel de sidekiq se puede ver en:**

http://rga.pormibarrio.uy/sidekiq/queues
