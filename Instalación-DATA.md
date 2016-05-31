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

**Para correr sidekiq (herramienta que procesa los emails y otras tareas):**

bundle exec sidekiq -q critical -q low -q default -v -L ./log/sidekiq.log -d

**Cola de trabajos en:**

http://rga.pormibarrio.uy/sidekiq/queues
