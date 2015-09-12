## peinjector-server

You can set all the options in the GUI (in the injector tab). All except one: 
**/etc/peinjector/config.ini**
```
persistent_ports=0
```
If the option is 1, then the port can not be changed from a distance (control port).
You need to restart the server with _sudo service peinjector restart_ to take effect.


## peinjector-control
 - default configuration with description: **/etc/peinjector-control/config_default.ini**
 - active configuration: **/etc/peinjector-control/config.ini**
 - webserver certificat (pub+priv): **/etc/peinjector-control/cert_example_do_not_use_this.pem** (replace it with your own!)


yala yala yala