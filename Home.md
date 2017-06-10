Welcome to the mq-worker wiki!

1. Extend the MQWorker class to create a worker for your project
2. Override the empty array of `$routing` with key-value pairs. Each key-value pair includes:
    * key: routeing key.
    * value: the name of the callback to be called when the given routeing key is received.
3. In the console command handler, create a new instance of the extended class and call the run method of it.