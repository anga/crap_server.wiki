If you want to handle manually the connections (close the connection manually), you have 2 methods.

The first one is `close`. This method will close automatically the connection, also if there still are data in the buffer to write. The another one is `close_after_write`. This method will close the connection just after finish to write everything, but will still open if you don't write in the buffer.

That's all, have fun!