*Just a pry debugging cheat sheet*

First of all install pry... obviously.

to set a breakpoint add this line of code in the file were you want to set it:

`binding.pry`

it could out output something like this in the shell:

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




