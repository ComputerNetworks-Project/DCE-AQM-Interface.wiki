# Timeline and Progress

#### About this Page

This page enlists the results of various discussions held by the team members and their mentors, in a chronological manner.

#### Note
**This page only highlights the sequence of events that took place during the project. The 'Resources' page contains all the different resources we used during the course of this project.**

### September 2018
1. Successfully built ns3-DCE
2. Instructed to explore the bridge between ns3 Stack and Linux stack, the 'kernel-socket-fd-factory.cc' file.
3. Instructed to learn about sysctl and explore its implementation in ns3-DCE.
4. Two Project choices offered - Adding support for iperf3 in DCE/ Implementing AQM interface in DCE
5. Clarifications regarding the aim of each project and a broad explanation of the approaches in either case.
6. Started reading up on the net_device structure to gain a basic understanding of the source code.

### October 2018
1. Selected the AQM interface project after internal discussions for roughly a week.
2. Instructed to understand usage of SimImported and SimExported structures.
3. Learnings from exploring sysctl:
    + Parameters changed in /proc/sys
    + CTL Table and its purpose - metadata of kernel params that can be modified by sysctl
3. Watched a YouTube playlist specific to the net_device structure, for better understanding due to lack of official documentation. Key Understandings from this:
    + Linked list implementation of the structure
    + Manipulation of interface name and index members of this structure
    + Traversal of the aforementioned linked list.
4. Found a member of net_device **ifr_qlen** which is of type **SIOCGIFTXQLEN**, that is related to getting and setting the transmit queue length of a device. Further attempts to find AQM related information in the structure were made.
5. An alternative approach discovered, using Linux tools like 'tc' (Traffic Control), 'ethtool', 'iptables' etc. on an ns3-DCE node. Referred to a Google+ Discussion regarding this approach. The discussion points out potential problems faced in the 'tc.c' file, but is outdated.
6. Found the AQM Schedulers implentation in ns3. Discovered the interface used to implement all the schedulers (traffic control helper.cc file)
7. Discussed an approach that involved trying to get the 'ifconfig' command to work on an ns3 node, before incrementally trying to implement other Linux commands.
8. Further exploration of sysctl implementation yielded the following
    + Found and examined the sysctlGet() function. Tried to understand its functionality. This involved trying to understand ScheduleWithContext().
    + Learnt that sysctlGet() and sysctlSet() both reference a function ScheduleTask(), and how the get or set operation is added to a queue of instructions.
9. More research about the 'tc' command points us to Netlink and the 'libnl' library that provides an interface similar to the one we need to develop in terms of functionality
10. After clarifications with the mentors, a better understanding of the bridge between Linux network stack and ns3 stack was developed. The learnings from this discussion:
    + Traced back functions from sysctl implementation to find a ScheduleTaskTrampoline() method. This finally led us to an 'event->invoke()' blocking call.
    + After skimming through the SimImported and SimExported structures and understood that the structures are used to send parameters to the Linux stack, where the output is computed and returned to ns3. This gave us the most clarity thus far on the bridging of the 2 network stacks.

### November 2018
We made progress on an entirely new approach, for which the wiki page can be found [here](https://github.com/ComputerNetworks-Project/DCE-AQM-Interface/wiki/The-tc-command-approach).