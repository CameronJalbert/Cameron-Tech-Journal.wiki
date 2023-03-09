# Overview 

I created a Lan with 2 routers and used Static Routing to allow for cross-packet sending between the hosts on either router.

## Things to note

* Use a VLSM calculator for easy subnetting and IP configuration
* RIP wasn't working and I don't know why So I used static instead. To do it, I would put the network address of the host I am trying to ping on the opposite router of that host. Then add its Subnet, and then add for the next hop the Network of the interconnected routers. 


### What gave you the most difficulty and what lessons learned do you wish to carry forward? 

* I found the most difficulty when it came time to use RIP
* I have yet to find a solution and will bring it up with my Prof soon
