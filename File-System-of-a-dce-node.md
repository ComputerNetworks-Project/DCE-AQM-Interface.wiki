
**dce** / Direct Code Execution is a module for ns-3 which helps execute userspace and kernelspace network protocols or applications without source-code changes. 

In this wiki-page, let us understand the File System of a dce node. 

Build ns-3-dce before proceeding with this article. 

Let us take **iperf** for example. Let us run **dce-iperf** and then continue our discussion. 

1. In the **ns-3-dce** folder, let us run the **dce-iperf** application. 

        ~/Desktop/dce-testing/dce/source/ns-3-dce$ ./waf --run dce-iperf 
        dce_testing/dce/source/ns-3-dce$ ./waf --run dce-iperf
        Waf: Entering directory `~/Desktop/dce-testing/dce/source/ns-3-dce/build'

        --------------------------------------------------------------------
        Python bindings compilation 
        --------------------------------------------------------------------
        [ 10/324] Creating build/lib/pkgconfig/libns3-dev-netlink-debug.pc
        [111/324] Creating build/lib/pkgconfig/libns3-dev-dce-debug.pc
        Waf: Leaving directory `~/Desktop/dce-testing/dce/dce_testing/dce/source/ns-3-dce/build'
        Build commands will be stored in build/compile_commands.json
        'build' finished successfully (0.257s)
        ~/Desktop/dce-testing/dce-source/ns3-dce$ 

2. The **iperf** network application ran successfully and generated directories **files-0** and **files-1**. 

        ~/Thegoal/sem5/CN_Project/dce/dce_testing/dce/source/ns-3-dce$ ls -l
        total 19096
        -rw-rw-r--  1 adwi adwi     243 Jul  6 21:49 AUTHORS
        drwxrwxr-x  3 adwi adwi    4096 Jul  6 21:49 bindings
        drwxrwxr-x 15 adwi adwi    4096 Nov  4 21:50 build
        drwxrwxr-x  4 adwi adwi    4096 Jul  6 21:49 doc
        drwx------  3 adwi adwi    4096 Jul  6 23:01 elf-cache
        drwxrwxr-x  4 adwi adwi    4096 Nov  4 14:46 example
        -rw-r--r--  1 adwi adwi 5050677 Nov  4 21:50 exitprocs
        drwxrwx---  3 adwi adwi    4096 Nov  4 21:50 files-0
        drwxrwx---  3 adwi adwi    4096 Nov  4 21:50 files-1
        -rw-rw-r--  1 adwi adwi   18092 Jul  6 21:49 gpl-2.0.txt
        drwxrwxr-x  2 adwi adwi    4096 Jul  6 21:49 helper
        -rw-rw-r--  1 adwi adwi 7056376 Nov  4 21:50 iperf-ns3-0-0.pcap
        -rw-rw-r--  1 adwi adwi 7056376 Nov  4 21:50 iperf-ns3-1-0.pcap
        drwxrwxr-x  7 adwi adwi    4096 Aug 25 19:40 model
        drwxrwxr-x 19 adwi adwi    4096 Nov  4 21:32 myscripts
        -rw-rw-r--  1 adwi adwi    4959 Nov  4 14:47 NetAnim.xml
        drwxrwxr-x  2 adwi adwi    4096 Jul  6 21:49 netlink
        drwxrwxr-x  2 adwi adwi    4096 Sep 15 19:13 ns3waf
        drwxrwxr-x  2 adwi adwi    4096 Jul  6 22:04 objdir
        -rw-rw-r--  1 adwi adwi    1896 Jul  6 21:49 README.md
        -rw-rw-r--  1 adwi adwi   12847 Jul  6 21:49 RELEASE_NOTES
        drwxrwxr-x  3 adwi adwi    4096 Jul  6 21:49 test
        -rwxrwxr-x  1 adwi adwi   79686 Jul  6 21:49 test.py
        -rw-rw-r--  1 adwi adwi     130 Jul  6 21:49 testpy.supp
        drwxrwxr-x  3 adwi adwi    4096 Sep 12 17:08 utils
        -rw-rw-r--  1 adwi adwi    4188 Jul  6 21:49 utils.py
        -rwxrwxr-x  1 adwi adwi  100743 Jul  6 21:49 waf
        drwxrwxr-x  2 adwi adwi    4096 Sep 15 19:13 waf-tools
        -rw-rw-r--  1 adwi adwi   44829 Nov  2 07:33 wscript
        -rw-rw-r--  1 adwi adwi   10006 Jul  6 21:49 wutils.py
        -rw-r--r--  1 root root    8207 Sep 15 19:13 wutils.pyc

    * The **dce-iperf.cc** script created **2** nodes - nodes-0 and nodes-1. So, the output of nodes-0 is stored in files-0 directory and that of nodes-1 is stored in files-1 directory. 

3. What are **files-0** and **files-1** ?

* They are **file-systems** of the 2 nodes. Let us consider **files-0** to understand this better. 

* This is what **files-0** directory have: 

        ~/Desktop/dce_testing/dce/source/ns-3-dce/files-0$ ls
        var

* Let us see what the **var** directory have: 

        ~/Desktop/dce_testing/dce/source/ns-3-dce/files-0/var$ ls
        log
        ~/Desktop/dce_testing/dce/source/ns-3-dce/files-0/var$ cd log
        ~/Desktop/dce_testing/dce/source/ns-3-dce/files-0/var/log$ ls
        26481
        ~/Desktop/dce_testing/dce/source/ns-3-dce/files-0/var/log$ cd 26481/
        ~/Desktop/dce_testing/dce/source/ns-3-dce/files-0/var/log/26481$ ls
        cmdline  status  stderr  stdout

* **var** directory has only 1 directory - **log** and it has only 1 directory with name **26481**. 

* The **26481** directory has 4 files - **cmdline**, **status**, **stderr**, **stdout**. Let us look into each of these files. 

        ~/Desktop/dce_testing/dce/source/ns-3-dce/files-0/var/log/26481$ cat cmdline
        iperf -c 10.1.1.2 -i 1 --time 10

        ~/Desktop/dce_testing/dce/source/ns-3-dce/files-0/var/log/26481$ cat status
        Start Time: NS3 Time:          0s (           +699999999.0ns) , REAL Time: 1541348405
            Time: NS3 Time:          0s (           +699999999.0ns) , REAL Time: 1541348405 --> Starting: /home/adwi/Desktop/dce_testing/dce/build/bin/iperf
            Time: NS3 Time:         11s (         +11882185599.0ns) , REAL Time: 1541348411 --> Exit (0)
        
        ~/Desktop/dce_testing/dce/source/ns-3-dce/files-0/var/log/26481$ cat stderr
        
        ~/Desktop/dce_testing/dce/source/ns-3-dce/files-0/var/log/26481$ cat stdout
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
        
        ~/Desktop/dce_testing/dce/source/ns-3-dce/files-0/var/log/26481$

* The **cmdline** file has the commandline command iperf along with certain required arguments. 

* The **status** file has details about when the Simulation started and when it ended - timestamps. 

* The **stderr** file has nothing because the **iperf** program ran successfully. 

* The **stdout** file has the **output** of iperf. 

We saw what everything **files-0** has, but what is **files-0** directory?

It is the **/** or **root** directory of **node-0**. 

4. Let us leave dce for a moment and talk about the file system of a **normal** linux machine. 

* This is what my **/** directory looks like: 

        /$ ls
        bin    core  home            lib    libx32      mnt   root  snap  tmp  vmlinuz
        boot   dev   initrd.img      lib32  lost+found  opt   run   srv   usr  vmlinuz.old
        cdrom  etc   initrd.img.old  lib64  media       proc  sbin  sys   var

* The **var** directory we encountered in **files-0** directory is the same as the **var** directory present at the root directory of a normal Linux machine. 

* Let us explore more into the **var** directory of a normal Linux machine. 

* **var** stands for **variable** . It contains **system-data** that varies with time. Let us look into the **var** directory of my Linux machine. 

        /var$ ls
        backups  cache  crash  lib  local  lock  log  mail  metrics  opt  run  snap  spool  tmp  www

* It has a lot of directories in it. Let us focus on the **log** directory. 

        /var/log$ ls
        alternatives.log       auth.log       dpkg.log.3.gz    lastlog            unattended-upgrades
        alternatives.log.1     auth.log.1     dpkg.log.4.gz    lightdm            upstart
        alternatives.log.2.gz  auth.log.2.gz  dpkg.log.5.gz    mysql              uwsgi
        alternatives.log.3.gz  auth.log.3.gz  faillog          nginx              vbox-setup.log
        alternatives.log.4.gz  auth.log.4.gz  fontconfig.log   postgresql         vbox-setup.log.1
        alternatives.log.5.gz  boot.log       fsck             speech-dispatcher  vbox-setup.log.2
        apport.log             bootstrap.log  gpu-manager.log  syslog             vbox-setup.log.3
        apport.log.1           btmp           hp               syslog.1           wtmp
        apport.log.2.gz        btmp.1         installer        syslog.2.gz        wtmp.1
        apport.log.3.gz        cups           iptraf           syslog.3.gz        Xorg.0.log
        apport.log.4.gz        dist-upgrade   kern.log         syslog.4.gz        Xorg.0.log.old
        apport.log.5.gz        dmesg          kern.log.1       syslog.5.gz        Xorg.1.log
        apport.log.6.gz        dpkg.log       kern.log.2.gz    syslog.6.gz        Xorg.1.log.old
        apport.log.7.gz        dpkg.log.1     kern.log.3.gz    syslog.7.gz
        apt                    dpkg.log.2.gz  kern.log.4.gz    sysstat


* It basically has logs of several different things. There is Package Manager Log, Authentication Logs(**auth.log**), Kernel Log(**syslog**) and much more. 

Now, let us come back to dce and compare the **files-0** with **/** directory of a real Linux machine. 

1. **files-0** is the root directory of a dce-node and **/** is root directory of a real node. 

2. **files-0** is a simple. The only thing we need and care from the dce-simulator is the output of **iperf**. That is generated by dce-simulator in the form of **log** present inn **var** directory. The **var** directory of a normal node has loads of information. 

3. The **log** file of **files-0/var** is minimalistic. It perfectly has what we are looking for. It has all details related to the simulation. 


The concept to understand is, every **dce-node** is like a real-node with required functionalities. It has a **file system** but a very minimalistic one. 

* The **cmdline** output is **iperf -c 10.1.1.2 -i 1 --time 10**. Consider this. You create a node. How would you work with it, execute commands, applications? You would need a commandline shell for it. The **bash** shell you see while downloading and building dce is exactly for this purpose. An actual **bash** shell is run on the **dce-node**. The command **iperf -c 10.1.1.2 -i 1 --time 10** is executed using the bash shell. 

* That was a small explanation and comparision of File Systems of a dce-node and a real Linux machine. 


As a part of our project, we were given as task of making the **tc** (traffic-control) command run on a **dce-node**. While we were working on the task, we realized that the dce File System is not so simple. Take a look at this directory. 

        ~/Desktop/dce_testing/dce/build$ ls
        bin  bin_dce  etc  include  lib  lib64  sbin  share  usr  var

* Look at this. This looks very similar to a File System on a real machine. 

* Let us explore the **bin** directory. 

        ~/Desktop/dce_testing/dce/build$ ls bin
        bash             dccp-client                       dce-trace-full-dumbbell
        bashbug          dccp-server                       dce-tuto1
        bug1167          dce-bash-simple                   dce-tuto2
        ccnbasicconfig   dce-bt1                           dce-tuto3
        ccnbx            dce-ccn-cache                     dce-twin
        ccnc             dce-ccnd-linear-multiple          dce-udp-perf
        ccncat           dce-ccnd-short-stuff              dce-udp-simple
        ccncatchunks     dce-ccnd-simple                   dce-wifi-ccnx
        ccncatchunks2    dce-ccnd-udp-2-nodes              dce-xfrm
        ccn_ccnbtoxml    dce-ccn-exp1                      freebsd-iproute
        ccnd             dce-ccn-mt1                       iperf
        ccndc            dce-ccn-vlc                       lanceur
        ccndlogging      dce-cradle-mptcp                  linear-udp-perf
        ccndsmoketest    dce-cradle-simple                 mcreceive
        ccndstart        dce-dccp                          mcsend
        ccndstatus       dce-dctcp-17                      my-client
        ccndstop         dce-debug-aspect                  my-serveur
        ccndumpnames     dce-emu-ping                      mytest
        ccndumppcap      dce-freebsd                       ns3-dev-bench-packets-debug
        ccnfilewatch     dce-httpd                         ns3-dev-bench-simulator-debug
        ccnget           dce-iperf                         ns3-dev-print-introspected-doxygen-debug
        ccnhexdumpdata   dce-iperf-emulation               ns3-dev-raw-sock-creator-debug
        ccninitkeystore  dce-iperf-heterogeneous-multihop  ns3-dev-tap-creator-debug
        ccnlibtest       dce-iperf-mptcp                   ns3-dev-tap-device-creator-debug
        ccnls            dce-iperf-multi                   tcp-client
        ccnnamelist      dce-linux                         tcp-loopback
        ccnpeek          dce-linux-simple                  tcp-server
        ccnpoke          dce-ltp                           tenseconds
        ccnput           dcemakeversion                    test-runner
        ccnr             dce-mptcp-lte-wifi                udp-client
        ccnrm            dce-mt2                           udp-echo-client
        ccnsendchunks    dce-mt3                           udp-echo-server
        ccnseqwriter     dce-ping                          udp-perf
        ccnsimplecat     dce-ping-mt1                      udp-server
        ccnslurp         dce-sleep                         unix-client
        ccn_splitccnb    dce-tap-ccnd                      unix-server
        ccnsyncslice     dce-tap-udp-echo                  vdl-dce-twin
        ccnsyncwatch     dce-tap-vlc                       wget
        ccntestloop      dce-tcp-ns3-nsc-comparison
        ccn_xmltoccnb    dce-tcp-simple

* It has all executable of the **dce-xxxx.cc** scripts. 

* Let us now look at **etc** directory: 

        ~/Desktop/dce_testing/dce/build/etc$ ls
        iproute2  wgetrc

* On a real linux machine, you will find many files in **/etc** directory. But the point to note is that  you will also find **iproute2** directory. It has a few files required to run the iproute2 tool suite. 

* Finally, look at **sbin** directory: 

        ~/Desktop/dce_testing/dce/build/sbin$ ls
        arpd    ctstat  ifcfg   ip      nstat   routel  rtmon  rtstat  tc
        bridge  genl    ifstat  lnstat  routef  rtacct  rtpr   ss

*  It has **ip**, **tc**, **ss** which are 3 popular tools belonging to the **iproute2** suite. 

Let us take a deroute and look at the file **ns-3-dce/linux-stack-helper.cc**. It has this function: 

        void
        LinuxStackHelper::RunIp (Ptr<Node> node, Time at, std::string str)
        {
        #ifdef KERNEL_STACK
        DceApplicationHelper process;
        ApplicationContainer apps;
        process.SetBinary ("ip");
        process.SetStackSize (1 << 16);
        process.ResetArguments ();
        process.ParseArguments (str.c_str ());
        apps = process.Install (node);
        apps.Start (at);
        #endif
        }

*  The **RunIp** function runs the **ip** command on a **dce-node**. If there is a function written, this is definitely possible. But the **ip** command accesses many files in different parts of the **/** directory. The DCE File System has only the **var** directory. How is this adding up? 

* We checked out the files used by **ip** when we execute **ip addr show** on a **real machine** using a tool called **strace**.  

        1. open("/etc/ld.so.cache", O_RDONLY|O_CLOEXEC) = 3
        2. open("/lib/x86_64-linux-gnu/libdl.so.2", O_RDONLY|O_CLOEXEC) = 3
        3. open("/lib/x86_64-linux-gnu/libc.so.6", O_RDONLY|O_CLOEXEC) = 3
        4. open("/etc/iproute2/group", O_RDONLY)   = 5
        5. open("/etc/iproute2/rt_scopes", O_RDONLY) = 5

* The first 3 are Shared Libraries(Dyanmic Linker, Libc - Standard C Library). 

* What interested us are the **4** and **5**. They are accessing **/etc/iproute2/group** and **/etc/iproute2/rt_scopes**. All this is on a real machine. 

* We also confirmed the location of the **ip** executable in the file-system of a real machine. 

        ~/Desktop/dce_testing/dce/source/ns-3-dce/helper$ which ip
        /sbin/ip


After all this, we now compared our observations of running **ip**, files it accessed with the **File System** present in the **build** directory. We confirmed that the **DCE File System** is not just **files-X** with a **var** directory but it is the complete File System present in the **build** directory. 

So, this was about the File System of a dce-node. 
After this, we realized how powerful and beautiful ns-3-dce is. 

PS: 

1. Credits to our senior Leslie Monis who helped us figure out that there is a **RunIp** function in the LinuxStackHelper. This gave a huge boost to our understanding. 

2. Are there a few dots which are still not connected?  

Absolutely. 

a. Why is the output File System just **files-X** with a **var** directory whereas the actual File System is that developed and mature? Is the complete FS exported to a dce-node during simulation and then stripped down to give only the **var** directory? 

b. The **tc** command accesses the **/proc** directory for information. The **/proc** is a directory which has information about the active kernel, currently running processes. So, **/proc** is not present in the FS present in the **build** directory. That is because the **/proc** directory comes into picture only at runtime - when a system is up and running. So, one question is dce-node is setup, is the **/proc** directory constructed during node creation and destructed during termination? 

c. And many more questions we don't even know. 

3. To know more about running **tc** on a dce-node, follow **this** link. 

NOTE: We did not read dce code to get to this conclusion. It was all in the reverse manner. We executed commands, analyzed and examined how they ran successfully and drew these conclusions. 