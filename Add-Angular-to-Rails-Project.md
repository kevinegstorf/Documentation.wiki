# Adding Angular to Project.
- Create rails project

```
rails new YOURAPP
```
- Then cd to it

- Add bower ruby gem to Gemfile
 ```
gem 'bower-rails'
```
- Then bundle install

- Add ```Bowerfile``` in root of application
add this line in the Bowerfile:

```
asset 'angular', '~> 1.5'
resolution 'angular', '1.5'
```

- Run the following command
```
bundle exec rake bower:install
```

- Add Angular to js asset pipeline
```
//= require angular
```
# Test if it works

- Add Angular test route

```
get 'angular_test', to: 'angular_test#index'
```
- Add Angular test controller
```
class AngularTestController < ApplicationController
  def index
  end
end
```
- Add Angular index view
```
%article{"ng-app" => "angular_test"}
  %header
    %h1{"ng-if" => "name"} Hello, {{name}}
  %section
    %form.form-inline
      .form-group
        %label{:for => "name"} Name
        %input.form-control{:autofocus => "", :name => "name", "ng-model" => "name", :placeholder => "Enter your name", :type => "text"}
```
- Add Angular test js file
```
angular.module('angular_test',[ ]);
```
Start server

```
rails server
```
checkout this page
[http://localhost:3000/angular_test]('http://localhost:3000/angular_test')







