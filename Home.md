# ControlSocket

## What is ControlSocket?

ControlSocket provides a streamlined socket interface for remotely controlling projects via network connections.  Functions are invoked via a simple command interface that can be configured on the host server to do anything you can do on that host system via command line specification.  The configuration XML specifies commands and arguments that can be bound to arguments provided in the inbound interface. 

## What is is good for?

For plenty of applications, a web service interface (OliWeb, or any other CGI-enabled web server) will do just fine.  For applications requiring lower latency or less network overhead, however, web services can be too slow/bloated (all that HTTP header data and what have you).  

The ControlSocket interface has a few advantages over a web service interface:

* Client maintains connection to server until disconnecting
* Interface is very lightweight
* Mapping of services is very light compared to setting up a web server and mapping REST interfaces or what have you

## How do I talk to it?

A simple way to test services is to use telnet (connecting to default ControlSocket port of 8089, which you can change to whatever you want it to be).  You'll see telnet connect to your remote server as shown:

    pi@raspberrypi ~ $ telnet 192.168.1.106 8089
    Trying 192.168.1.106...
    Connected to 192.168.1.106.
    Escape character is '^]'.

On the host machine, you'll see ControlSocket bind to the incoming connection:

## How else do I talk to it?

I am working on the ControlSurface app for phone/tablet now, which will allow use of mobile device touch interfaces to operate.  I'm also looking at socket interfaces to drive it from within a web browser.  

But any program that can connect to a port on a remote machine and supply commands per the spec below will work just fine!

# Interface Specification

The interface to ControlSocket uses a narrow subset of TCL.

* Every command consists of a list of words
* The first word indicates the 