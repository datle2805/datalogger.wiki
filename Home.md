Welcome to the datalogger wiki!
### Brief
Using STM32F746 discovery board to make a data logger.
Data logger get input from UART1 Rx pin. Default baudrate is 256000kps. All setup for UART can change in debug.h file.
Data logger will echo current data got and save it to uSD card.

### How to connect.
![Wiring](https://c2.staticflickr.com/8/7070/27361467890_cf472f8d47_b_d.jpg)
Remember to insert uSD card before start.
### Working.
  Currently I connect it to Smarthome gateway. After enable debug of gateway.
  Here is result.
 ![](https://c2.staticflickr.com/8/7355/27030823013_881b8bc7ef_b_d.jpg)
![The wall after many plug and play the testing](https://c2.staticflickr.com/8/7351/27566664851_d86097c742_b_d.jpg)
