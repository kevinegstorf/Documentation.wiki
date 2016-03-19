# Adding Angular to Project.
- create rails project

```
rails new YOURAPP
```
- cd to it

- add bower ruby gem to Gemfile
 ```
gem 'bower-rails'
```
- bundle install

- add ```Bowerfile``` in root of application
add this line in the Bowerfile:

```
asset 'angular-mocks'
asset 'angular-route'
asset 'angular-resource'
asset 'angular', '~> 1.5'
resolution 'angular', '1.5'
```

- run the following command
```
bundle exec rake bower:install
```

# Test if it works

- Add angular test controller






