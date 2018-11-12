### Initial Approach
Use the [net_device](https://elixir.bootlin.com/linux/latest/source/include/linux/netdevice.h#L1521) structure present in the linux kernel and figure out if there are parameters in this structure that we could use to alter the AQM algorithm being used by a particular network interface. While following the initial approach, we came across some really good resources:
+ An article titled [Queueing in the Linux Network Stack](https://www.coverfire.com/articles/queueing-in-the-linux-network-stack/) that properly explains what a queueing discipline is and talks a bit about where IP packets are queued in the kernel and some mechanisms to reduce queueing latency.
+ A [pdf](https://www.net.t-labs.tu-berlin.de/teaching/ss08/RL_labcourse/docs/08-lartc.pdf) from TU Berlin  neatly explaining how queuing disciplines are implemented in in Linux, the concept of which disciples are classful and which are classless, the types of TOS (Type of Service) bits packets have in their IP header and which packets are mapped to which  band of which queuing discipline.   
+ An article titled [Twenty Thousand Leagues under Code](http://wiki.linuxwall.info/doku.php/en:ressources:dossiers:networking:traffic_control) of the Journey to the Center of the Linux Kernel.It described exactly what happens between a packet is received at the NIC to when it is pushed into layer 4 of the network stack. Here is an image from that article for reference:

![img](http://wiki.linuxwall.info/lib/exe/fetch.php/en:ressources:dossiers:networking:core_network_stack_en.png)

### The 'tc' Approach

The **tc** command is used in Linux to show/manipulate traffic control settings. Hence, this command is used to get and set AQM parameters. One of the crucial aspects of this command is its ability to work with **qdiscs**, short for queueing disciplines. The simplest qdisc is pfifo (Pure First In First Out).


On digging deep into the initial approach, we realised that the [iproute2](https://wiki.linuxfoundation.org/networking/iproute2) package is included in the kernel present in DCE. iproute2 further includes utilities like ip and **tc**!

While we were showing one of our mentors the [dce-ping.cc](https://github.com/direct-code-execution/ns-3-dce/blob/master/myscripts/ping/dce-ping.cc) program that we had got to work, they had realized that there was a ```RunIp ()``` function being called in the program. On further inspection, we found the function definition of ``` RunIp ()``` and realised there is a line called ``` process.setBinary("ip")```, so he told us that if this is the way it is implemented and since ip is a utility of iproute2, then even the tc utility must be supported and we could possibly call tc similarly by doing something like ``` process.setBinary("tc") ```

```
void RunIp (Ptr<Node> node, Time at, std::string str)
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
```
Hence, we created our own such function, in `linux-stack-helper.cc` as follows:
```
void RunTc (Ptr<Node> node, Time at, std::string str)
{
#ifdef KERNEL_STACK
  DceApplicationHelper process;
  ApplicationContainer apps;
  process.SetBinary ("tc");
  process.SetStackSize (1 << 16);
  process.ResetArguments ();
  process.ParseArguments (str.c_str ());
  apps = process.Install (node);
  apps.Start (at);
#endif
}
```
Essentially, the above function takes in a pointer to a node in ns3 and a string as parameters. The string is nothing but the Linux command we wish to execute with all the appropriate flags and options specified. It must be noted that we are using this function to link with the tc binary and hence the string must be a valid tc command for proper functioning. 

The plan was for us to:
+ Create a folder called tc in `dce/source/ns3-dce/myscripts/`.
+ Create a file `dce-tc.cc` in `dce/source/ns3-dce/myscripts/tc/` that will mirror the `dce-ping.cc` file in `dce/source/ns3-dce/myscripts/ping/`. The script will use the same topology and the only difference is in the function that was being called (RunTc instead of RunIp) on lines 89 and 92.
+ Compile and run the script. 
+ Observe the stdout and stderr by checking the logs of each node that was created. The description of the filesystem of a dce node is a part of this wiki and can be found [here](https://github.com/ComputerNetworks-Project/DCE-AQM-Interface/wiki/File-System-of-a-dce-node)

#### Results of the approach thus far

There were several issues that we encountered initially:
+ On trying to execute `qdisc add dev sim0 root handle 1: htb default 20`, we ran into an `RTNETLINK answers: Operation not supported` error. This was discovered by running `cat stderr` in the log folder of one of the nodes.
+ We then ran the most basic tc command: `tc qdisc show`, and ran into an `RTNETLINK answers: No file or directory` error.

After encountering such errors, we came across [this resource](https://www.google.com/url?q=https://superuser.com/questions/232807/iproute2-not-functioning-rtnetlink-answers-operation-not-supported&sa=D&source=hangouts&ust=1541770485449000&usg=AFQjCNHIcr7IMMrgJ0jpjZZCBBoH7LnarA) and found that certain parameters required for AQM Scheduling had not been enabled in the .config file. We have created a separate article detailing the enabling and disabling of such features, that can be found [here](https://github.com/ComputerNetworks-Project/DCE-AQM-Interface/wiki/Enabling-and-Disabling-features-in-liblinux.so).

After enabling the features as well as adding some features to the .config file, we rebuilt the **liblinux.so** shared object, and sure enough were given prompts to confirm enabling of the features after running the `make library ARCH=lib` command.

After completing the aforementioned steps, the command ``` qdisc add dev sim0 root handle 1: htb default 20 ```. But no other command worked. Since all this command does is that it says for a particular class of packets, used the ```htb``` (Hierarchical Token Bucket) Qdisc based on the TOS (Type of Service) bits of a packet, but one still needs to add this as a filter (such as u32 or flow) which was not working. 

However, after discussion with our mentors, we realised that the filesystem of a dce node is very very limited as compared to that of a device using the actual linux stack. 

We ran the `strace tc qdisc show` to observe what all folders were being accessed and learnt that there were accesses being made to the **/proc/net/psched** file. Many of the folders being accessed were not present in the dce node virtual filesystem, thus resulting in missing directory and file errors.

In order to verify that we were on the right track, we manually copied the required folders to the filesystem of the dce node and saw that the command was indeed working. This only confirmed the fact that the approach could produce results as it belonged to the iproute2 package which also had the ip command that was successfully running using a similar approach.

At present, we are hoping to find all the dependencies for the tc command as it is impractical to run strace for each command and determine the required folders. 
