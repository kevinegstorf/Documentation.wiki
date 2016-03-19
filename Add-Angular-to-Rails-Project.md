# Adding Angular to Project.
1. create rails project

```
rails new YOURAPP
```
2. cd to it

3. add bower ruby gem to Gemfile
 ```
gem 'bower-rails'
```
5. bundle install

4. add ```Bowerfile``` in root of application
add this line in the Bowerfile:

```
asset 'angular-mocks'
asset 'angular-route'
asset 'angular-resource'
asset 'angular', '~> 1.5'
resolution 'angular', '1.5'
```

5. run the following command
```
bundle exec rake bower:install
```

# Test if it works

1. Add angular test controller






