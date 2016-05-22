
First Download [Heroku toolbelt](https://toolbelt.heroku.com/)

open a terminal session and cd to your project
Logging in 
```
heroku login 
```

inside the project do 

```
heroku create
```

now it has created a new heroku project

to deploy do

```
git push heroku
```
 pls note that you need to have a postgres db in production to deploy it on Heroku

add these gems to the gemfile

```
gem 'pg'
gem 'rails_12factor'
```


then setup the database on heroku run

```
heroku run rake db:migrate
```

check the console

```
heroku run rails c
```
to open up the app from the terminal in a browser run

```
heroku open
```


