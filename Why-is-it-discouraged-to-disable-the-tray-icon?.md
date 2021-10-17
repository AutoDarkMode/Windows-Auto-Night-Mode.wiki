The Auto Dark Mode tray icon is the main control interface in order to properly stop the service. It also easily tells you when it is running and when it is not.
Disabling the tray icon is a **visual effect only.**
There is still a background process running when it is hidden, it is just no longer visible to the user.

### Behavior specific to 10.0.1.26 (stable)
Currently, when disabling the tray, there is no way to exit the service other than killing it via task manager.
This is considered an unclean shutdown. A future release address this by allowing to stop the service using a terminal command that is passed to the service via the messaging server.