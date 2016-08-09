We will do a basic echo server.

First, create a new ruby file:

`nano my_server.rb`

Now, put this inside:
```ruby
    require 'crap_server'

    CrapServer::Application.configure do |conf|
        conf.auto_close_connection = false
    end

    CrapServer::Application.run! do |data|
      if data.strip !~ /^exit$/i
        write data
      else
        close
      end
    end
```
Run it with:

`ruby my_server.rb´

Now you can test it in a new command line with:

`telnet 127.0.0.1 7331`

The server will echo your message until you write `exit`. When you write `exit`, the server will close the connection.

Lets explain it line by line.
```ruby
    require 'crap_server'
    
    CrapServer::Application.configure do |conf|
        conf.auto_close_connection = false
    end
```
This will tell to CrapServer to prevent to close automatically the connection after write in the socket. We want to close the connection manually.
```ruby
    CrapServer::Application.run! do |data|
```
That is the main loop application.

```ruby
    CrapServer::Application.run! do |data|
      if data.strip =~ /^exit$/i
        close
      else
        write data
      end
    end
```

Ok, this is easy to understand. First, check if the command sended is the word _exit_, if it is, we close the connection. Else, if is not, we write the same message to the client. Note that we use _strip_, because in the message, we send the new line character.

That is all, have fun!