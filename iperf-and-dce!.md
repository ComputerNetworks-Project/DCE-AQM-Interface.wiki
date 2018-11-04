When we first started exploring DCE / Direct Code Execution, the  first thing we were asked to do after building DCE is to run the **iperf** application and checkout the output. 

In this wiki-page, we will do the same. We will run iperf on dce. But before doing that, we will see what **iperf** is and then we will move to execution of iperf in dce. 

### What is iperf? 

From the manpage of iperf, this is what it is. 

    IPERF(1)                                    User Manuals                                   IPERF(1)

    NAME
           iperf - perform network throughput tests

It is a tool which performs network throughput tests. 

What is throughput? It this context, it is the maximum amount of data which can be processed by a node per unit time. Data can be either sent or received. 

So, iperf is a tool which measures maximum amount of data which can be processed by a node. 

First, let us run **iperf** on our machines, understand what exactly it does and later move to dce. 

This is the manpage description of iperf. 

        DESCRIPTION
        iperf  is  a tool for performing network throughput measurements.  It can test either TCP or
       UDP throughput.  To perform an iperf test the user must establish both a server (to  discard
       traffic) and a client (to generate traffic). 

1. There are important points to note here. It must establish a **server** and a **client** where client generates traffic and server discards the traffic. Look at this diagram: 

        Traffic Generator                               Traffic absorber / sink

            ---------                                       ---------    
            |       |                                       |       |
            |Client |  ---------------------------------->  |Server |
            |       |                                       |       |
            ---------                                       ---------

* It is pretty straight forward. Client simply generates some bits. Server receives those bits. 

Let us take a practical example. (on real machine)

Open up **2** terminals, one for server(terminal-0) and other for client(terminal-1). 

### Setting up the server

**nc** / **netcat** is a very network tool used for various purposes. We will use **nc** to set up a server. 

On terminal-0, execute this command: 

        $ nc -l 5001



* And it feels the program is stuck in an infinite loop but no. Let us understand what happened. 

* **-l** stands for **listen** for an incoming connection. 

* **5001** specified the port number. So, **nc** is now listening for an incoming connection at port 5001. This is the server because it is listening for a connection. But why 5001 specifically? The iperf client will send all its traffic / series of bits to port 5001 if not explicitly specified. So, Server is set to 5001. You may set it to any other port you want. 

* Now, we have a server waiting for traffic!

### Setting up the client

Our **client** has to be **iperf**. It will generate traffic and give reports about network. It will calculate throughput, bandwidth, network delay etc., 

Let us run **iperf -c < IpAddress > -i 1 --time 10** on terminal-1. IP Address of my machine is **10.52.89.2**. So, I will execute **iperf -c 10.52.89.2 -i 1 --time 10**

Let us understand what these options mean: (Refer to manpage)

1. **-c** option is used to specify the IP Address of the server. In our case, the Client and Server are the same machine or the same IP Address. So, IP Address = My IP Address. Your IP Address might be different. Just execute **ifconfig** and get your machine's IP Address. 

2. **-i** option is used to specify the pause between periodic bandwidth reports. It basically means, we will get a bandwidth every 1 second in our example because we have done **-i 1**. If we had done **-i 10**, we would get a report every 10 seconds. 

3. **--time** is used to specify the total amount of time the client should transmit bits. 

Now, that everything is clear, let us go ahead and run iperf. 

### Analysis

1. On the client side, after 10 seconds, this is the output. You have a lot of information here. 

        ~$ iperf -c 10.52.89.2 -i 1 --time 10
        ------------------------------------------------------------
        Client connecting to 10.52.89.2, TCP port 5001
        TCP window size: 2.50 MByte (default)
        ------------------------------------------------------------
        [  3] local 10.52.89.2 port 40912 connected with 10.52.89.2 port 5001
        [ ID] Interval       Transfer     Bandwidth
        [  3]  0.0- 1.0 sec  18.4 MBytes   154 Mbits/sec
        [  3]  1.0- 2.0 sec  9.62 MBytes  80.7 Mbits/sec
        [  3]  2.0- 3.0 sec  9.75 MBytes  81.8 Mbits/sec
        [  3]  3.0- 4.0 sec  9.00 MBytes  75.5 Mbits/sec
        [  3]  4.0- 5.0 sec  9.75 MBytes  81.8 Mbits/sec
        [  3]  5.0- 6.0 sec  9.12 MBytes  76.5 Mbits/sec
        [  3]  6.0- 7.0 sec  9.12 MBytes  76.5 Mbits/sec
        [  3]  7.0- 8.0 sec  10.5 MBytes  88.1 Mbits/sec
        [  3]  8.0- 9.0 sec  8.88 MBytes  74.4 Mbits/sec
        [  3]  9.0-10.0 sec  10.4 MBytes  87.0 Mbits/sec
        [  3]  0.0-10.1 sec   105 MBytes  87.1 Mbits/sec


2. The server side is just oozing bits. It was just a series of **1234567890** - it probably could be something else. 

Whole point is, some data flowed from client to server and client made the calculations. 

3. Look at client's output. It has got really interesting parameters and numbers. 

* It is a TCP Connection. It specifies the default window size also. 
* And there are 10 entries of (Interval, Transfer, Bandwidth). 

This is just a basic example. You can play around with iperf. It supports UDP traffic also.

I hope you have understood what **iperf** is, what is it used for and how do we use it on real machines. 


Now, let us come to dce. 

(Assuming you have already built ns-3-dce)

Let us directly run **dce-iperf**. 

        ~/Desktop/dce_testing/dce/source/ns-3-dce$ ./waf --run dce-iperf
        Waf: Entering directory `/home/adwi/Desktop/dce_testing/dce/source/ns-3-dce/build'

        --------------------------------------------------------------------
        Python bindings compilation 
        --------------------------------------------------------------------
        [ 10/324] Creating build/lib/pkgconfig/libns3-dev-netlink-debug.pc
        [111/324] Creating build/lib/pkgconfig/libns3-dev-dce-debug.pc
        Waf: Leaving directory `/home/adwi/Desktop/dce_testing/dce/source/ns-3-dce/build'
        Build commands will be stored in build/compile_commands.json
        'build' finished successfully (0.973s)
        
        ~/Desktop/dce_testing/dce/source/ns-3-dce$

* Let us look into the 2 directories **files-0** and **files-1**. 

1. **files-0**: 

* Let us focus on **files-0/var/log/PID/stdout**. Let us see what the **stdout** file contain: 

        ------------------------------------------------------------
        Client connecting to 10.1.1.2, TCP port 5001
        TCP window size:  128 KByte (default)
        ------------------------------------------------------------
        [  3] local 10.1.1.1 port 49153 connected with 10.1.1.2 port 5001
        [ ID] Interval       Transfer     Bandwidth
        [  3]  0.0- 1.0 sec   640 KBytes  5.24 Mbits/sec
        [  3]  1.0- 2.0 sec   512 KBytes  4.19 Mbits/sec
        [  3]  2.0- 3.0 sec   512 KBytes  4.19 Mbits/sec
        [  3]  3.0- 4.0 sec   640 KBytes  5.24 Mbits/sec
        [  3]  4.0- 5.0 sec   512 KBytes  4.19 Mbits/sec
        [  3]  5.0- 6.0 sec   512 KBytes  4.19 Mbits/sec
        [  3]  6.0- 7.0 sec   640 KBytes  5.24 Mbits/sec
        [  3]  7.0- 8.0 sec   512 KBytes  4.19 Mbits/sec
        [  3]  8.0- 9.0 sec   512 KBytes  4.19 Mbits/sec
        [  3]  9.0-10.0 sec   640 KBytes  5.24 Mbits/sec
        [  3]  0.0-10.2 sec  5.62 MBytes  4.64 Mbits/sec

* So, it has the report. And **node-0** is the Client. 

2. **files-1**: 

* This is what stdout had: 

        ------------------------------------------------------------
        Server listening on TCP port 5001
        TCP window size:  128 KByte (default)
        ------------------------------------------------------------
        [  4] local 10.1.1.2 port 5001 connected with 10.1.1.1 port 49153
        [ ID] Interval       Transfer     Bandwidth
        [  4]  0.0-11.2 sec  5.62 MBytes  4.23 Mbits/sec

* This also has some report. This is different with what we saw using **nc**. 

* Look into what **cmdline** file has. You will see that it uses **iperf -s -P 1** as the server instead of **nc -l 5001**. So, iperf on the server side also prepares a report. 

I hope you have understood what iperf is, what it does and how it is run on dce. 

**PS**: 

1. To know in detail about running iperf on dce, refer the **example/dce-iperf.cc** - The **dce** script written to run **iperf** on dce. This will give you a lot of clarity. 

2. To know more about **files-X** / File System on a dce-node, refer this [Link](https://github.com/ComputerNetworks-Project/DCE-AQM-Interface/wiki/File-System-of-a-dce-node)