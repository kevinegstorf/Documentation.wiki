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

- add Angular to js asset pipeline

# Test if it works

- Add Angular test route

```
```
- Add Angular test controller
```
```
- Add Angular index view
```
```
- Add Angular test js file








