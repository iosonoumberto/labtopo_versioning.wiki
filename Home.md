This repo provides a simple set of scripts that can be used to quickly save and version juniper device configuration in a github repo branch.

The main idea behind this tool is that a repo branch represents a "version" of our network.

Let's make an example! We have a small lab we use to learn and test different solutions.
First, we create a github repo called, let's say, "testing_lab".
Then, we set up all the devices with basic config (e.g. interfaces with IP addresses, lldp, AS, etc...). We might save all those configs in a branch called "base_network". This way, we know our repo has a branch with all the basic configuration of our devices.
Next, we configure and IGP and some BGP sessions. At this point, we might create a new branch called "igp_bgp" with these updated configurations.
Similarly, we might add some services like L3VPN and VPLS and store the working configurations in a branch called "services_l3vpn_vpls".
We would end up with a repo with 3 branches: base_network, igp_bgp, services_l3vpn_vpls.


We have different stages of our network stored in an organized (versioned) way.

This also means that we can easily restore one of them.
A second script aims at loading a given existing branch into our network so to bring our network back to that known working state.