# Anorexic (Pre 0.5.2 - read the ReadMe for updated info)

A thin, lightweight, barebones, mutli-threaded Ruby alternative to Rails (ROR) and Sinatra frameworks... so thin, it's anorexic!

The philosophy is simple - pristine, simple and dedicated gems for each functionality allow for a custom made framework that is exactly the right size during runtime.

Anorexic is a barebones DLS that can run with or without Rack and offers single-port as well as multi-port service for basic and advanced web services alike.

...and since it's all pure Ruby, it's as easy as it gets.

## building your own web server in two lines

Here is a basic web server in two lines of code:
```ruby
require 'anorexic'

# set up a non-secure service on port 80
listen 80, root: File.expand_path(Dir.pwd, 'public')
```

or, add an encrypted service and a description of the `/people` behind your web app:

```ruby
require 'anorexic'

# set up a non-secure service on port 80
listen 80, root: File.expand_path(Dir.pwd, 'public')

# set up a encrypted service on port 443, works only with some servers (i.e. thin, webrick)
listen 443, server: 'thin', ssl_self: true, root: File.expand_path(Dir.pwd, 'public') 

shared_route('/people') { |req, res| res.body << "I made this :-)" }
```

## an MVC RESTful framework for web apps

seems like a lot of capital letters, but our hungry Anorexic will eat them up with ease.

let's write a controller class (that's the MVC part):

```ruby
class Controller
	def index
		"Hello World!"
	end
	def show
		"You're looking for: #{params[:id]}"
	end
	def debug
		binding.pry
		true
	end
	def delete
		"did you try /#{params["id"]}/?_method=delete"
	end
end
```

then, start our server:

```ruby
require 'pry'
require 'anorexic'
require 'thin' # will change the default server to thin automatically.

listen
route "/users" , Controller
route "/" , Controller

```

did you notice the `show` and `delete` methods? those are RESTful - more on that some other time, we can learn more by watching what happens.

try:
* http://localhost:3000/
* http://localhost:3000/hello
* http://localhost:3000/users
* http://localhost:3000/users/hello
* http://localhost:3000/debug

Nice, right?

We thought so - so here we are.

## what about advanced features?

since Routes can overlap and even be defined using Regexp, we can manage our own great magic classes without having an overweight app.

here's some food for thought:

```ruby
require 'pry'
require 'anorexic'
require 'thin'

class ReWriteController
	# using the before filter and regular expressions to make some changes.
	def before
		result = request.path.match /^\/(en|fr)($|\/.*)/
		if result
			params["locale"] = result[1].to_sym
			request.path_info = result[2]
		end
		return false
	end
end

class Controller
	def index
		return "Bonjour le monde!" if params[:locale] == :fr
		"Hello World!"
	end
	def show
		return "Vous êtes à la recherche d' : #{params[:id]}" if params[:locale] == :fr
		"You're looking for: #{params[:id]}"
	end
	def debug
		binding.pry
		true
	end
	def delete
		"Mon Dieu! Mon français est mauvais!" if params[:locale] == :fr
		"did you try /#{params["id"]}/?_method=delete"
	end
end

listen

route "*" , ReWriteController

route /^\/[\d\+\-\*\/\(\)\.]+$/ do |request, response|
	message = (request.params[:locale] == :fr) ? "La solution est" : "My Answer is"
	response.body << "#{message}: #{eval(request.path[1..-1])}"
end

route "/users" , Controller

route "/" , Controller
```

try:
* http://localhost:3000/
* http://localhost:3000/users
* http://localhost:3000/users/hello
* http://localhost:3000/(5+5*20-15)/9

Do we have your attention now?