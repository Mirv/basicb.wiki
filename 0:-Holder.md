https://www.digitalocean.com/community/tutorials/how-to-use-irb-to-explore-ruby

https://ruby-doc.com/docs/ProgrammingRuby/html/irb.html
https://ruby-doc.com/docs/ProgrammingRuby/html/irb.html

https://www.youtube.com/watch?v=29MAL8pJImQ&feature=youtu.be&t=12s

add method missing to class to get rails to magic your methods incase of typos

## Random stuff:

- `alt+s` swap terminal for text editor
- `f6` to hide terminal
- learn to grep / count files better

---
## Heroku


* First ... I moved all the files to the root except bin & ...
* Second ... Need to assert db is good & that password is in ENV, then that we used heroku config to pass ENV var to heroku ... https://coderwall.com/p/djrfra/pass-the-database-pwd-to-rails-with-an-environment-variable
* Clear

```
https://devcenter.heroku.com/articles/getting-started-with-ruby#define-config-vars
heroku local // set up the local vars
heroku config // view vars using 
heroku pg
heroku config --app basic-borders
heroku logs --app basic-borders
https://devcenter.heroku.com/articles/connecting-to-heroku-postgres-databases-from-outside-of-heroku
https://devcenter.heroku.com/articles/rails-database-connection-behavior
heroku logs --tail --ps postgres --app basic-borders
```
## Secretkey handling 
... [link](https://stackoverflow.com/questions/18556955/heroku-config-secret-key-base-error)
1. set .gitignore to not handle the file
2. once heroku app is pushed first time with `heroku create <name>` then in config vars paste it

Alt 1 & 2 rely on environmental variables holding the keys then feeding them into heroku console by hand or script (pushing a file specially to just heroku not git repo)

Alternative 1: if desired use yml style env variable reading in database.yml `<%= ENV['SECRET_TOKEN'] %>`

Alternative 2:  don't ignore `secret_key_base=ENV['SECRET_TOKEN']`

### Setting a secret

rake secret ( always add in a few hex-bits here at beginning or end incase the hashing algorithm is comprimised )
---
Unix Commandline tools ... grep / awk / sed / etc
> `grep <blah> file`
> `cntrl+r search cmd history`
---

`  <%= f.submit(@recipe.new_record? ? 'Create Recipe' : 'Edit Recipe', class: "btn btn-success")%>`

---
### Super villain coding rules ...

* Though shalt never hide a form attribute & then click the triangle to hide that section of code.
* Rails routes order critical when adding named routes - name route after the resource it's aliasing
* Never ever capitolize your column names for scaffolds when declaring :references ... 'Xxx:references' -> 'xxx:references'
* My error fixes will always contain a link in issues to the codebase with solution
* Use `something.&`, `.try`, `.try-try` etc to dodge nil [Link](http://mitrev.net/2015/06/07/the-null-object-pattern/)
* AND, OR ... have lowest operating precedence, use them to dodge nilclass not set evaluations by checking object is set first, then the variables on it or methods, associations etc
* there is a `.none` option for relationships with AR after rails 4

---
### More bootswatch / bootstrap

* https://github.com/plataformatec/simple_form/wiki/Bootstrap-component-helpers
* How to in cocoon - https://github.com/nathanvda/cocoon#render_options
* This is the setup process in detail:  https://github.com/plataformatec/simple_form/issues/1040#issuecomment-40869004

Loading modules in rails console: 
```
load "#{Rails.root}/app/classes/filler.rb"
```
Console tricks - [Link](https://rubyplus.com/articles/3461-Console-Tricks-in-Rails-5)
Checking all load paths - `bin/rails runner 'p ActiveSupport::Dependencies.autoload_paths'`
Checking secrets in console - `Rails.applications.secrets`
Trying to load env in console `require dotenv` - [Link](https://stackoverflow.com/questions/29823257/env-not-being-loaded-in-test-environment-in-rails-with-rspec)
Fixes for rails directory - https://blog.bigbinary.com/2016/01/14/rails-5-supports-rake-commands-using-rails.html

Rails style guide: https://github.com/bbatsov/ruby-style-guide

Rails relationships ...

has_one is NOT has_many ... creating & building require special methods create_<model> or build_<model> ... [Link](http://guides.rubyonrails.org/association_basics.html#the-has-one-through-association)

---
### Testing & Debugging
```
[raise | abort] params.inspect  # Pulls hash of params out of rails controller

rails console -e=test

```
2.3.1 :028 > ary = Dash.reflect_on_all_associations.select { |a| a.options[:dependent] == :destroy }.map(&:name)
```

>> location = Movie.instance_method(:average_stars).source_location

>> tail -f log/development.log

Cleaning up console ...

* Stackoverflow w/solid answers - [Link](https://stackoverflow.com/questions/4929078/how-to-sign-in-a-user-using-devise-from-a-rails-console)

* Link to signing into devise via console - need to disable the crsf token or such  - [link](http://www.timbiden.com/log-authenticated-devise-user-rails-console/)

```
require "pp"
pp User.reflect_on_all_associations
If doing this in irb, then 
```
>> pp User.reflect_on_all_associations; nil   ## The pp (pretty-print) library formats nested inspects pretty nicely.


byebuy - eval <x>, debug (params) //shows request url, bt //aka backtrace

bin/rails test test/models/article_test.rb:6 # run specific test and line

$ bin/rails test test/models/article_test.rb -n test_the_truth

bin/rails test test/controllers # run all tests from specific directory

rails test test/models/article_test.rb

Capybara  - https://github.com/wojtekmach/minitest-capybara-example/blob/master/test/integration/home_test.rb

```
Assert_select - Counting elements - 2nd example - [Link](http://apidock.com/rails/ActionController/Assertions/SelectorAssertions/assert_select)

https://mattbrictson.com/minitest-and-rails
https://semaphoreci.com/community/tutorials/how-to-test-rails-models-with-minitest
railscasts.com/episodes/264-guard?view=asciicast

always updating... ruby 2.3.1, rails 5+, less-rails fix, before_filter into before_action

...your stuff is never loading...https://hackhands.com/rails-nameerror-uninitialized-constant-class-solution/

rvm use default ruby-2.3.1
---
### config alterations

- For models sub dirs - [Link](http://stackoverflow.com/questions/18934115/rails-4-organize-rails-models-in-sub-path-without-namespacing-models)
- For seeds - [Link to namespaced](http://stackoverflow.com/questions/19872271/adding-a-custom-seed-file)
- Set default - ` rvm --default use 2.1.1 `
---
### Devise helpers

-To verify if a user is signed in, use the following helper:

-user_signed_in?
-For the current signed-in user, this helper is available:

-current_user
-You can access the session for this scope:

-user_session

---
sort cat tail | > uniq (only dupes next to each other, sort first)
* sed 's/<target>/<replace with>' ... also with a /g at the end for global replacement on the line
* nano / PS1 (console) / HOME / PATH

--- 
---
PSQL - postgres

> Login to default user:  sudo -u postgres psql

> * some user doesn't exist on fresh install (os directory most of time) - https://stackoverflow.com/questions/48177191/linux-fedora-cannot-run-psql-command-in-terminal-role-does-not-exist
> * sudo apt update && sudo apt install postgres libpg-dev && gem install pg # Jared's magic
> * sudo apt-get install postgresql libpq-dev  # jared's last step of fix to install files for postgres
> * Start service ... `sudo service postgresql start`
> * `echo "alias dbup='sudo service postgresql start'" >> ~/bash_aliases`
> * refresh `source ~/.bash_profile`
> * `sudo service postgresql reload` to start/stop changes instead
> * https://community.c9.io/t/setting-up-postgresql/1573
> * https://community.c9.io/t/default-sudo-password/955/2 - passwords for CLOUD9
> * https://github.com/Aerogami/guides/wiki/Cloud9-workspace-setup-with-Rails-and-Postgresql
> * can alter connection style from os supplied user (ubuntu or postgres) with nil password to md5 or the more secure ... `sudo vi /etc/postgresql/9.3/main/pg_hba.conf`

Official 

> http://www.postgresqltutorial.com/postgresql-create-database/

Really good postgres

https://chartio.com/resources/tutorials/how-to-set-the-default-user-password-in-postgresql/
> postgres=# 
> CREATE ROLE nolog_user WITH PASSWORD 'pass1';
> CREATE ROLE mirv CREATEDB;
 

Cloud9
```
Step 1. Create a Cloud9 workspace.
On the Cloud9 dashboard, click “Create a new workspace”.
Enter a Workspace Name (e.g. “fiveminute-api”)
Enter a Description (e.g. “Sample Rails 5 API with Postgres”)
Select the “Blank” template
Feel free to leave all other fields at the defaults
Click “Create Workspace” and wait for your workspace to load up.
Step 2. Install Node.js
Update apt-get and install Node.js by entering the following at the shell prompt you see in your workspace.
$ sudo apt-get update
$ sudo apt-get install nodejs
Step 3. Install Rails
$ gem install rails -v ‘5.0’
$ rails new /home/ubuntu/workspace --api --database=postgresql

... adapt or merge ...

$ rails new todos-api --api -T
```

---

setup ... 

`bundle exec rake rails:update:bin`

---

API calling ...

built in only - hard way - only useful in tests where you can't gem in useful tools
- Ruby docs on [Net::HTTP](https://docs.ruby-lang.org/en/2.0.0/Net/HTTP.html) - 2 call process, first process string into URI and then use best method {get|get_response|etc} to call URI