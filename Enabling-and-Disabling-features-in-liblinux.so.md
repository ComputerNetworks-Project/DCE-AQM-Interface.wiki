In this wiki-page, we will see how to go about enabling or disabling features in **liblinux.so** which is the Linux Kernel in the form of a shared object file.

#### Let us first look at this particular file's location:

The **net-next-nuse-4.4.0** directory in the path **dce/dce/source** is the complete Userspace Linux Kernel. This is almost same as the source code of the actual linux kernel which you can download [here](https://www.kernel.org).

#### Contents of **net-next-nuse-4.4.0** directory:  

        net-next-nuse-4.4.0$ ls
    arch   certs    CREDITS  Documentation  firmware  include  ipc     Kconfig  lib                liblinux.so  Makefile  net     README.md       samples  security  tools  virt
    block  COPYING  crypto   drivers        fs        init     Kbuild  kernel   liblinux-4.4.0.so  MAINTAINERS  mm        README  REPORTING-BUGS  scripts  sound     usr

This is comparable to the actual Linux Kernel. 

There are 2 Shared Libraries(**.so** files) here. They are **liblinux.so** and **liblinux-4.4.0.so**. Let us see what they are: 

    net-next-nuse-4.4.0$ ls -l liblinux*
    -rwxrwxr-x 1 adwi adwi 52845712 Nov  4 21:56 liblinux-4.4.0.so
    lrwxrwxrwx 1 root root       17 Nov  4 21:56 liblinux.so -> liblinux-4.4.0.so

So, **liblinux-4.4.0.so** is the original shared object and **liblinux.so** is a Soft Link to it. 

The **liblinux.so** is the complete Linux Kernel in the form of a Shared Library. This Shared Library is used by **dce-scripts** if the simulation wants to use Linux Network Stack instead of ns3 Network Stack, hence giving it the **Direct Code Execution** Functionality. 

The Linux Kernel has a lot of features in it. Not all are enabled. There are some features which are enabled by default. But if we want features for our work, we have to enable some of them manually.

#### Manual Enabling of Features:
In the **net-next-nuse-4.4.0** directory, there is a **.config** file. It is huge file with a list of features where a few are enabled and a few are disabled. Let us look at a few entries in the .config file: 

    CONFIG_XFRM_IPCOMP=y
    CONFIG_NET_KEY=y
    CONFIG_NET_KEY_MIGRATE=y
    CONFIG_INET=y
    CONFIG_IP_MULTICAST=y
    CONFIG_IP_ADVANCED_ROUTER=y
    # CONFIG_IP_FIB_TRIE_STATS is not set
    CONFIG_IP_MULTIPLE_TABLES=y
    CONFIG_IP_ROUTE_MULTIPATH=y
    CONFIG_IP_ROUTE_VERBOSE=y
    # CONFIG_IP_PNP is not set
    CONFIG_NET_IPIP=y
    CONFIG_NET_IPGRE_DEMUX=y

You can see that some are set to **y** which means they are enabled. Some are commented out susing **#** saying **not set**. 

Our task was to enable all **aqm** algorithms in the Linux Kernel. What this means is, when the **liblinux.so** is built, it has the sourcecode of all **aqm** algorithms and they are usable by the dce-simulation scripts.

To build the liblinux.so along with aqm algorithms, we had to set a few **CONFIG_** entries to **y** and we also had to add new **CONFIG_** entries. We found [this stackoverflow answer](https://superuser.com/questions/232807/iproute2-not-functioning-rtnetlink-answers-operation-not-supported). Take a look at this: 




    SOLVED:

    Here is the most thorough list for getting iproute2 to work with your kernel:

    CONFIG_NETFILTER_NETLINK=y 
    CONFIG_NETFILTER_NETLINK_QUEUE=y 
    CONFIG_NETFILTER_NETLINK_LOG=y 
    CONFIG_NF_CT_NETLINK=y 
    CONFIG_SCSI_NETLINK=y 
    CONFIG_IP_ADVANCED_ROUTER=y 
    CONFIG_NET_SCH_INGRESS=y 
    CONFIG_NET_SCHED=y 
    CONFIG_IP_MULTIPLE_TABLES=y 
    CONFIG_NETFILTER_XT_TARGET_MARK=y

This is from the stack overflow answer. 

So, we had to open the **.config** file, if the entry is present, set it to **y**. If the entry is not present, then add a **new entry**. 

After making all the required changes in the **.config** file, you run this command: 

    net-next-nuse-4.4.0$ make library ARCH=lib

This command just compiles all the C sourcefiles, links them and creates the **liblinux.so**. This [file](https://drive.google.com/file/d/1kpn8sUCqB5pSWBoXdilSKpFD7F5F6DzJ/view?usp=sharing) is the complete output of the above command. You can use it for reference. 

If everything goes fine, the required features will have been enabled successfully.

In a similar manner you can disable features also. But for this, be sure of what you are doing because disabling something critical might cause the kernel not to function properly. 

So, this is how features can be enabled / disabled in the user-space linux kernel used by dce. 
