*Just a pry debugging cheat sheet*

First of all install pry... obviously.

to set a breakpoint add this line of code in the file were you want to set it:

`binding.pry`

just run the rails server.
the shell output will stop at the breakpoint that you have set.

it could output something like this in the shell:

```
     1: module RmOidcEngine
     2:   class ApplicationController < ActionController::Base
     3:     protect_from_forgery with: :exception
     4: 
     5:     include Concerns::OktaAuthentication
 =>  6:     binding.pry
     7: 
     8:     before_action :check_authorization_redirect
     9: 
```

when this is set you can see what objects , classes, methods and instance variables are available up to this breakpoint.

ok next up is the command cheat sheet to see which commands you can use to look at the code:

instance_variables shows the instance variables
methods shows the methods

ls lists 

nesting shows where you are 

exit moves up one class like cd ..

cd you can use cd to go into 







