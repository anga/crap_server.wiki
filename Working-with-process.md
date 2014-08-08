Because Crap Server is a multi process server, you must take care of what do you expect to be shared between connections. As example, if you want to open only one db connection for all queries and Crap will execute the app in different process, you must have a way to execute a code just at the begging of spawn a new process.

To do it, you must execute:

    CrapServer::Application.per_process do
      puts "Hello! I'm a process!"
    end

The block inside per_process will be executed each time a new process is spawned. There you can open your connection to a db like:

    class MyDB
      def self.connect
	  # ...
      end

      def self.query(string)
	  # ...
      end
    end

    CrapServer::Application.per_process do
      logger.debug "Connectiong to the db"
      MyDB.connect
    end

    CrapServer::Application.run! do |data|
      MyDB.query('select * from users;') do |row|
	# ...
      end
    end

That's all, have fun!