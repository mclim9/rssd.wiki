## VISA Instrument Communication
- All instruments drivers inherit from yaVISA.py
- yaVISA.py assumes VISA connection.
- yaVISA.py requires installation of VISA driver on local machine


## Socket Instrument Communication
- yaVISA_socket.py replaces VISA open, write, & query methods with socket equivalent.
- Steps:
  - delete/rename jaVISA.py
  - rename jaVISA_socket.py to jaVISA.py
  - your code will now make socket connections alone.

### Socket port
- Default `instrument.jav_Open('192.168.1.10')` opens w/ port 5025
- Specify port w/ `
instrument.jav_Open('192.168.1.10',port=100)`## Py