## Setup the project

    $ git clone git@github.com:crowdint/kardex-crowdint-com.git
    $ cd kardex-crowdint-com && bundle install

### Set up the repos for different environments

    $ git remote add origin git@github.com:crowdint/kardex-crowdint-com.git
    $ git remote add heroku git@heroku.com:kardex-crowdint-com.git
    $ git remote add integration git@heroku.com:kardex-integration.git

* origin - for `development`
* heroku - for `production`
* integration - for `production`

### Database creation

Create the db

    $ rake db:create:all
    $ rake db:migrate
    $ rake db:seed

Get all migrations from badges_engine:

    $ rake badges_engine:install:migrations

