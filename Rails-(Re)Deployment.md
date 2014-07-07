The initially deploy is described in the [README](https://github.com/OpenDemocracyManitoba/winnipegelection/blob/master/README.md).

Redeployment:

* `cd /var/www/winnipegelection/production`
* `git pull`
* `RAILS_ENV=production bundle exec rake db:migrate`
* `RAILS_ENV=production bundle exec rake assets:precompile`
* `touch tmp/restart.txt`