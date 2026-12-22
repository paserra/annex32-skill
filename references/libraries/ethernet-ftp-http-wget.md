<!-- Annex32 manuale 2.99.29, sezione "ETHERNET Module W5500" (testo verbatim, immagini omesse) -->

ETHERNET Module W5500

An Ethernet module based on the chipset WIZnet W5500 can be connected to the module using SPI interface.
These modules are very cheap and available on Ebay at less than 5€.

This picture shows 2 modules based on this chipset which have been successfully tested with Annex32.

This schematic shows how to connect the W5500 module to the ESP32 module.

This module permits to connect the ESP32 to the network using a wired connection.
Annex32 implements the functionalities to send and receive TCP and UDP packets.
It can be used in ADDITION to the existing WI-FI functionalities, as it exposes all the functionalities permitting to communicate with other modules / web services.
However, Annex32 cannot be administered through this connection, administration must continue to be done using Wi-Fi.
The actual implementation introduces a new keyword, ETHERNET, which is used as the prefix for all the commands / functions related to it.
For simplicity, all the commands / functions replicate the same existing Wi-Fi functionality.
For example Ethernet.wget$ is the equivalent of wget$, Ethernet.IP$ is the equivalent of IP$, etc.

a = ETHERNET.init( cs_pin [, ip$, mask$, gateway$ ] ) Initialise the interface, variable a holds the status result.
If ip, mask, gateway are not defined, the module will request a DHCP address from a DHCP server.
DHCP status returns =0 if failed to receive a DHCP IP, =1 if DHCP IP received successfully, =2 if using a manually configured fixed IP address, =-1 if ethernet module not found, =-2 if UTP cable is not
connected

a$ = ETHERNET.IP$ returns the IP address of the module (same format as IP$)

a$ = ETHERNET.WGET$( url$, [port] ) same as WGET$ but the syntax has been modified also for the WGET$
make a GET request on a remote server. The arguments http_server [, port ]
the format of the url is [protocol]://web_address:port/path
Example for the same website (all are valid):
print ethernet.wget$(“jsonplaceholder.typicode.com/posts”) ‘ use by default the port 80
print ethernet.wget$(“http://jsonplaceholder.typicode.com/posts”) ‘ use by default the port 80
print ethernet.wget$(“jsonplaceholder.typicode.com:80/posts”) ‘ define the the port 80
print ethernet.wget$(“jsonplaceholder.typicode.com/posts”, 80) ‘ define the the port 80

Another example
print ethernet.wget$("http://portquiz.net:8080/") ‘ define the port 8080
print ethernet.wget$("http://portquiz.net/", 8080) ‘ define the port 8080

a$ = ETHERNET.WPOST$( url$, [ [, port | payload$] [,port] ] )
make a POST request on a remote server
the arguments http_server [ [, port | payload$] [,port] ]
the format of the url is [protocol]://web_address:port

These functions :

ETHERNET.UDP.BEGIN    ETHERNET.UDP.STOP    ETHERNET.UDP.WRITE    ETHERNET.UDP.REPLY    ETHERNET.UDP.READ$    ETHERNET.UDP.REMOTE$

Have the same function and format as the corresponding wifi versions but are for the ethernet network

WEB SERVER:

ETHERNET.SERVER.BEGIN [port] ‘ start the ethernet web server on the defined port (by default 80)
ETHERNET.SERVER.STOP ‘ stop the ethernet web server

ETHERNET.SERVER.GETURL$ ‘ returns the url of the request done on the server
ETHERNET.SERVER.GETARG$ ‘ returns the arg from the request (same as
URLMSGGET$)

ETHERNET.SERVER.RETURN ret$ [, content_type$]
‘ permit to return a content to the caller page

EVENTS:
ONETHERNETUDP label
same event as ONUDP but for the ETHERNET

ONETHERNETURL label
Is triggered when a request is done with any url
The url can be read with the function ethernet.server.geturl$ and:
The arguments can be read with the function ethernet.server.getarg$

FTP
The File Transfer Protocol (FTP) is a standard network protocol used for the transfer of computer files between a client and server on a computer network.
Annex implements a function permitting to send files stored locally to the remote server.

The function is :

BAS.FTP$
The FTP port is defined by default at the standard value 21.

To send a file the command is

res$ =    BAS.FTP$(host$, login$, password$, file$, folder$)
Where :
  - host$ is the address of the FTP server
  - login$ is the login of the account on the FTP server
  - password$ is the password of the account on the FTP server
  - file$ is the file that will be sent
  - folder$ is the folder where the file will be sent

Note :
   - If the remote folder does not exist, it will be created automatically.
   - in this case make sure you have the right to create the directories on the FTP server

If the transmission was successful, the function returns a message like this:
     - 226 Transfer complete (153.536 KB/s).

In case of problems, the function returns a self explaining messages like this :
    - 550 Can't change directory to "/newfolder".
    - 530 Permission denied
    - -2 File not found
    - …...

Example :
res$ =    BAS.FTP$("192.168.1.57", "myLogin", "myPass", "/test.bas", "/")

This is a useful example that permit to backup the module sending all the local files to the FTP server

 ' FTP function example revised
 ' cicciocb 2019
 ' send all the local files to the remote server
 ' in the folder /
 ' The directory structure will be also copied

 'starts from the root
 d$ = FILE.DIR$("/")
 'Then lists all the files
 While D$ <> ""
   print "I'm sending ", d$
   path$ = left$(d$, instr(-1, d$, "/")) ' extract the path
   print bas.ftp$( "192.168.1.57", "robin", "hood", d$, path$)
   d$ = FILE.DIR$
 Wend
 end

Server data requests (GET, POST and PUT)
Annex includes the functionality to request/send data from/to the server using HTTP GET, POST and PUT requests.
The GET is the most common HTTP method, generally used to request (GET) data from a server but can also be used to send data to the server.
This is what your web browser does when typing a url in the address bar.
This method uses the url to include all the data to be transferred to the server and returns the answer from the server.
As support, there is a nice site https://jsonplaceholder.typicode.com/ that permits you to exercise into issuing GET requests.
For example, http://jsonplaceholder.typicode.com/comments/1 is composed of :

http:// => protocol. By default uses the port 80.
jsonplaceholder.typicode.com => base url
/comments/1 => url used to transfer arguments (comments = 1)

Another way to transfer arguments is using them after a ? as below:
http://jsonplaceholder.typicode.com/comments?id=1
In this case we transfer the request for comments with id=1

Another example : http://jsonplaceholder.typicode.com/comments?id=1&id=4
In this case we transfer the request for comments with id=1 and id=4.
To note that the arguments are composed of couples arg=value separated by &

The same requests can be done using an encrypted protocol, the https:// that uses the port 443 :
https://jsonplaceholder.typicode.com/comments?id=1&id=4 (to note the https://)

The POST method is less used than the GET but it is the most appropriate to send data to the server.
In contrast to the GET method where the data is transferred inside the url of the request, the POST method transfers the data in the body of the message.
The PUT method is very similar to POST but is generally used to modify a resource.

Annex implements 4 methods to make HTTP requests :

   -   WGET$(server$, port, [,rx_header] [,header$])
   -   WGET$(url$ [,rx_header] [,header$])
   -   WPOST$(server$, body$, port [,rx_header] [,header$] )
   -   WPOST$(url$, body$ [,rx_header] [,header$])
   -   WPUT$(server$, body$, port [,rx_header] [,header$] )
   -   WPUT$(url$, body$ [,rx_header] [,header$])
   -   WGETASYNC[(] server$, port, [,rx_header] [)]
   -   WGETASYNC[(] url$,[,rx_header] [)]

Basically WGET$ and WGETASYNC both do the same operation but WGET$ waits until the server answers whilst WGETASYNC continues the normal execution of the program and triggers (asynchronously) an
event when the answer arrives .

Example with WGET$ :
' do an HTTP GET request
a$ = WGET$("jsonplaceholder.typicode.com/comments?id=1&id=4", 80)
' do an HTTPS GET request
a$ = WGET$("jsonplaceholder.typicode.com/comments?id=1&id=4", 443)

' or with the alternative syntax

' do an HTTP GET request
a$ = WGET$("http://jsonplaceholder.typicode.com/comments?id=1&id=4")
' do an HTTPS GET request
a$ = WGET$("https://jsonplaceholder.typicode.com/comments?id=1&id=4")
' do an HTTPS GET request
a$ = WGET$("https://httpbin.org/get?Annex=10&GET=20&text=30&Data=40")

To note :
The leading HTTP:// or HTTPS:// must be removed if the port is specified
The protocol is specified using the port number; by default is HTTP but will be HTTPS if the port is 443.

Example with WPOST$ :
' do an HTTP POST request
a$ = WPOST$("ptsv2.com/t/annextest/post", "name=Annex&version=1.39", 80)
' check at https://ptsv2.com/t/annextest for the result

' or with the alternative syntax
a$ = WPOST$("http://ptsv2.com/t/annextest/post", "name=Annex&version=1.39")
'
a$ = WPOST$("http://httpbin.org/post?a=10", "Annex POST text Data")

To note :
The leading HTTP:// or HTTPS:// must be removed if the port is specified
The protocol is specified using the port number; by default is HTTP but will be HTTPS if the port is 443.

Example with WPUT$ :

' do an HTTP POST request
a$ = WPOST$("ptsv2.com/t/annextest/put", "name=Annex&version=1.39", 80)
' check at https://ptsv2.com/t/annextest for the result

' or with the alternative syntax
a$ = WPOST$("http://ptsv2.com/t/annextest/put", "name=Annex&version=1.39")
'
a$ = WPOST$("http://httpbin.org/put?a=10", "Annex POST text Data")

To note :
The leading HTTP:// or HTTPS:// must be removed if the port is specified
The protocol is specified using the port number; by default is HTTP but will be HTTPS if the port is 443.

Example with WGETASYNC:

ONWGETASYNC answer_done
' do an HTTPS GET request
WGETASYNC "jsonplaceholder.typicode.com/comments?id=1&id=4", 443
' or with the alternative syntax
'WGETASYNC "https://jsonplaceholder.typicode.com/comments?id=1&id=4"
Wait
answer_done:
Print WGETRESULT$
Return

To note :
The leading HTTP:// or HTTPS:// must be removed if the port is specified
The protocol is specified using the port number; by default is HTTP but will be HTTPS if the port is 443.
The brackets around WGETASYNC are optional.

Optionally it is possible to specify an extra parameter rx_header for WGET$, WPOST$, WPUT$ and WGETASYNC.
If this parameter is 1, the header of the received message will be included in the answer.
This will be helpful for debugging.
Note: if you don’t know what the header is, just ignore this option.

Another optional argument is header$ that enables you to include a specific header inside the content requested from the remote server.
It can be "Content-Type: application/json" or "Content-Type: text/html", for example.
Multiple information can be included simply separating each “key:value” couplet with chr$(10).
