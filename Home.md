# ControlSocket Overview

## What is ControlSocket?

ControlSocket provides a streamlined socket interface for remotely controlling projects via network connections.  Functions are invoked via a simple command interface that can be configured on the host server to do anything you can do on that host system via command line specification.  The configuration XML specifies commands and arguments that can be bound to arguments provided in the inbound interface. 

It is designed with Raspberry Pi projects in mind, but it will run on most any *NIX system including Mac OS-X.  

## What is is good for?

For plenty of applications, a web service interface (such as [OliWeb](https://github.com/m2ware/OliWeb), or any other CGI-enabled web server) will do just fine.  For applications requiring lower latency or less network overhead, however, web services can be too slow/bloated (all that HTTP header data and what have you).  

The ControlSocket interface has a few advantages over a web service interface:

* Client maintains connection to server until disconnecting
* Interface is very lightweight
* Trivial setup - can be up and running in five minutes
* Mapping of services is very simple compared to setting up CGI services on a web server

## What can it run on the host machine?

Shell scripts, python code, binaries, other ControlSockets... if you can call it with a command line argument, you can probably set up a ControlSocket service to invoke it remotely.

## How do I talk to it?

A simple way to test services is to use telnet (connecting to default ControlSocket port of 8089, which you can change to whatever you want it to be).  You'll see telnet connect to your remote server as shown:

    pi@raspberrypi ~ $ telnet 192.168.1.106 8089
    Trying 192.168.1.106...
    Connected to 192.168.1.106.
    Escape character is '^]'.

On the host machine, you'll see ControlSocket bind to the incoming connection:

    [2016-8-16 22:09:52]  Listening on port 8089...
    [2016-8-16 22:09:52]  Listening for inbound connections...
    [2016-8-16 22:09:56]  Binding inbound connection from 192.168.1.107

To use one of the test services, you can type (on the telnet client):

    echo "Hello, world!"
    OK

(Note the OK below the command - that was sent back from the server indicating success).  On the server side, you'll see:

    [2016-8-16 22:25:21]  Executing command:
    [/bin/echo][Hello, world!]
    Hello, world!

The "echo" command is one of several demo commands in the system.  It just calls the system echo command on the host system.  You can also try:

    ls -alt

Which also just maps to the system ls command, but in this case the optional flags argument will also be passed through to the call on the machine.

You can execute remote scripts in this same fashion going through telnet:

    pi@MyPi ~ $ ./sendCommands.sh | telnet 192.168.1.106 8089

where the sendCommand bash script looks like this:

    # Wait long enough for telnet to connect to remote server
    sleep 1
    # Dump some commands into the pipe
    cat commands.script

The command script then just consists of sequences of commands separated by semicolons or carriage returns.  This is one I wrote to make a pan-tilt camera controller do a little dance.  The command "gpio_pwm" invokes a command line utility of the same name that steers the servo motors (currently found in the OliWeb project, will be breaking that utility out shortly).

    gpio_pwm 20 10000 50 15;
    gpio_p2m 21 10000 50 15;

    gpio_pwm 20 10000 10 12;
    gpio_pwm 21 10000 10 18;
    gpio_pwm 21 10000 10 15;
    gpio_pwm 20 10000 10 15;
    gpio_pwm 20 10000 10 18;
    gpio_pwm 21 10000 10 12;
    gpio_pwm 20 10000 10 15;
    gpio_pwm 20 10000 10 12;
    gpio_pwm 21 10000 10 15;
    gpio_pwm 21 10000 10 18;

    gpio_pwm 20 10000 30 15;
    gpio_p2m 21 10000 30 15;

### How else do I talk to it?

I am working on the ControlSurface app for phone/tablet now, which will allow use of mobile device touch interfaces to operate.  I'm also looking at socket interfaces to drive it from within a web browser.  

But any program that can connect to a port on a remote machine and supply commands per the spec below will work just fine!

### What about with a web browser?  

Nope, that's what web servers are for (I'll plug [OliWeb](https://github.com/m2ware/OliWeb), which is a remote project-oriented ultralight web server).  ControlSocket doesn't speak HTTP and doesn't want to.  ControlSocket is pretty happy with its own hyper-minimal command interface.  

## I have different projects that I'd like to configure/run independent controllers for... can I run more than one on the same host machine?

Sure.  Just use a different port number for each one.

# Installation and Setup

[Working to eliminate the gcc-4.7 dependency now.  This is working on Mac OSX with vanilla gcc, will verify for RPi shortly since having to up-version gcc is a pain]

Once you've cloned the repository, go to the source directory and type make.  You will need gcc version 4.7 or greater since I'm using some C++11 features.  If you don't have it, then you can get it via

    sudo apt-get install gcc-4.7

Once it's built, just run it (./ControlSocket) and it will listen on the default port of 8089.  If you want to change this, you can override it in the config.xml which also includes the commands.

The default config file has a number of test services that you can play with.  To add new services, you just need to add a few lines to describe the arguments - see the section on configuration below.

# Interface Specification

The interface to ControlSocket uses a narrow subset of TCL ("TCL-like").  

* Every command consists of a list of words
* The first word indicates the command to be invoked 
* Subsequent words are arguments provided to the command
* Spaces separate words, unless double quotes are used (in which case all text within the quotes is a "word")
* Semicolons or carriage returns separate commands

While the interface spec follows TCL syntactic conventions as described above, ControlSocket is not a full-spec TCL implementation (no command substitution or variables or programming constructs - you pretty much just call commands).  

The general syntax for commands looks like:

    CommandName Arg1 Arg2 ... ArgN

The gpio_pwm command, for instance, is a "straight passthrough" command: the ControlSocket command syntax in this case happens to match the command-line syntax for invocation of the motor utility of the same name:

    gpio_pwm 21 10000 20 15

The args here (gpio pin number, microsecond pulse width at 100% duty cycle, number of pulses, duty cycle as whole-number percent) are mapped 1:1 with the command line arguments.  This is not a requirement though - we could just as easily hard-code some of the command line args and remove the corresponding args from the command interface or change the order or what have you.  The configuration is very flexible in terms of how arguments are passed - see the configuration section below for more details.

## Special Commands

There are a couple of special commands available that you will not see in the configuration file:

* "quit" will terminate the client session
* (...more coming soon to provide command and argument metadata)

## Return data

Every command will return one of the following:

---OK - the command completed successfully.
---ERR [#] - the command resulted in an error
---NO OP - The command sent does not map to a known service.

## Can it send other data back to the client through the connection?

Currently the answer is "no".  In the future the answer will be "yes", probably by (optionally, defined at the command level) capturing standard out and pushing back through the pipe.  

# Configuration

Configuring services just requires editing the config XML to include new commands.  The default config looks like this:

    <?xml version="1.0" encoding="utf-8" ?>

    <!-- Configuration settings for Control Socket -->
    <ControlSocket>

    <Configuration>
        <PortNumber value="8089" />
    </Configuration>

    <Commands>
        <Command keyword="gpio_pwm" binary="gpio_pwm" echo="false">
            <arg order="1" bindOrder="1" name="PinNumber" argString="" />
            <arg order="2" bindOrder="2" name="PulseTimeUs" argString="" />
            <arg order="3" bindOrder="3" name="PulseCount" argString="" />
            <arg order="4" bindOrder="4" name="DutyCycle" argString="" />
        </Command>
        <Command keyword="echo" binary="/bin/echo" echo="true">
            <arg order="1" bindOrder="1" name="FirstString" argString="" />
        </Command>
        <Command keyword="ls" binary="ls">
            <arg order="1" bindOrder="1" name="Flags" argString="" echo="true"/>
        </Command>
        <Command keyword="HelloWorld" binary="echo">
            <arg order="1" name="Dummy" argString="Hello, world!!!" />
        </Command>
        <Command keyword="BashTest" binary="/bin/bash">
            <arg order="1" name="ScriptName" argString="bashTest.sh" />
            <arg order="2" bindOrder="1" name="arg1" argString=""/>
            <arg order="3" bindOrder="2" name="arg2" argString=""/>
                <arg order="4" bindOrder="3" name="arg3" argString=""/>
            </Command>
        </Commands>
    </ControlSocket>

New commands are added to the control block.  Commands have the following attributes:

* keyword - This is the string that will cause the command to be executed when issued from the client machine
* binary - This is the command line on the host machine that will be called when the command is invoked
* echo - (coming soon)

Each command can have 0 or more arguments as well.  Arguments (specified by tag arg) have the following attributes:

* order - This is the order on the command line.  These don't have to be sequential, and can start with any number.
* bindOrder - This dictates which argument (word) in the input command this parameter should bind to.  These must be numbered 1,2,3,...,N where 1 indicates the first (non-command) keyword in the command string.  It is legal to skip values (meaning that there are elements of the command string that will never be bound to command line arguments).  If no bind order is provided, then the argument will still pass its argString as a command line argument.
* name - This is just a name, it has no functional behavior.
* argString - This string will be prepended to the corresponding command line argument.  For instance argString="--server=" would prepend the argument with "--server=", attaching the corresponding item from the command list thereafter.   

# Security

There isn't any!  It's a socket listener sitting on your machine, so any other computer that can connect to your machine from the internet can talk to it and invoke any of the commands that you have configured.  Keep this in mind when deploying your project, especially if you expose it to the outside world.  If this is unappealing, you can either keep it safely tucked away on your intranet or use firewall settings to limit access to that port.  

**[UPDATE]  While ControlSocket does not provide any sort of secure communications, there is a git project that can be used to wrap unsecured communications with SSL called [Hitch](https://github.com/varnish/hitch).  I am going to give this a whirl and provide further instructions for folks who want to add SSL for secure comms. **

# Known Issues

* If you pass in a bad config file, it will show an error message but continue to sit stupidly and listen, incapable of action
* Not properly capturing execution errors so it passes back "OK" even when there are execution errors on commands