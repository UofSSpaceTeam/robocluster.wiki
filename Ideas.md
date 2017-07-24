Any ideas you have for how to go about designing the library should go here.

Subscriber interface:
---------------------

 The generic subscriber interface could look like this:
```
 subscriber = Subscriber('tcp://localhost:9000')

 def handle_exit(message):
     exit()
 def handle_sensor(message):
     print("Raw: {}".format(message['value']))

subsciber.subscribe(exit, handle_exit)
```
