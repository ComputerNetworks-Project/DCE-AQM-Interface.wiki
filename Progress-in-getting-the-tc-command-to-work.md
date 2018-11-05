# Progress in getting tc command to work in DCE

Our initial approach to solve this problem was to have a look at the [net_device](https://elixir.bootlin.com/linux/latest/source/include/linux/netdevice.h#L1521) structure present in the linux kernel and figure out if there are parameters in this structure that we could use to alter the AQM algorithm being used by a particular network interface.   

While following this approach, we came across some really good resources. The first one was this Coverfire article [Queueing in the Linux Network Stack](https://www.coverfire.com/articles/queueing-in-the-linux-network-stack/) that explains really well what a queueing discipline is and talks a bit about where IP packets are queued in the kernel and some mechanisms to reduce queueing latency. It further led us to find this beautiful resource called [Twenty Thousand Leagues under Code](http://wiki.linuxwall.info/doku.php/en:ressources:dossiers:networking:traffic_control) of the Journey to the Center of the Linux Kernel.


This page was extremely useful. It described exactly what happens between a packet is received at the NIC to when it is pushed into layer 4 of the network stack. Here is an image from that article for reference:

![img](http://wiki.linuxwall.info/lib/exe/fetch.php/en:ressources:dossiers:networking:core_network_stack_en.png)


However, we realised that the [iproute2](https://wiki.linuxfoundation.org/networking/iproute2) package is included in the kernel present in DCE. iproute2 further includes utilities like ip and..... **TC**!

While we were showing one of our mentors the [dce-ping.cc](https://github.com/direct-code-execution/ns-3-dce/blob/master/myscripts/ping/dce-ping.cc) program that we had got to work, they had realised that there was a ```RunIp ()``` function being called in the program. On further inspection, we found the function definition of ``` RunIp ()``` and realised there is a line called ``` process.setBinary("ip")```, so he told us that if this is the way it is implemented and since ip is a utility of iproute2, then even the tc utility must be supported and we could possibly call tc similarly by doing something like ``` process.setBinary("tc") ```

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


TODO: explain happened when we tried implementing tc using the same logic, bugs we encountered and how we've started resolving them.