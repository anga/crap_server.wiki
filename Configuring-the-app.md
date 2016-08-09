In the first tutorial we saw one of some available options. In this chapter we will see more options.

To configure your app, you need to do this:
```ruby
    CrapServer::Application.configure do |conf|
       # conf.some_config_option = some_value
    end
```
Note that this need to be executed before execute `run!` method.

### List of options:

* **port**: Set the port that the app will be listening. By default, use 7331 port.
* **read_buffer_size**: Set the maximum read buffer size. By default 16K.
* **max_pending_connections**: Set the maximum number of pending connections before raise an exception. By default, set the maximum allowed by the OS.
* **auto_close_connection**: Close the connection automatically after write the whole buffer or after finish to execute the code if nothing is in write buffer.
* **log_file**: The log file. Must be an IO Object. By default STDOUT.
* **log_level**: The log level. See Logger ruby object. By default Logger::DEBUG.
* **pool_size**: Pool thread size. The number of thread to run per process.

That's all, have fun!