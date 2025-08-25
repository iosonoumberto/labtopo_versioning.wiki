### This repo provides a simple set of scripts that can be used to quickly save and version juniper device configuration in a github repo branch.

The main idea behind this tool is that a repo branch represents a "version" of our network.

_Let's make an example! We have a small lab we use to learn and test different solutions._
_First, we create a github repo called, let's say, "testing_lab"._
_Then, we set up all the devices with basic config (e.g. interfaces with IP addresses, lldp, AS, etc...). We might save all those configs in a branch called "base_network". This way, we know our repo has a branch with all the basic configuration of our devices._
_Next, we configure and IGP and some BGP sessions. At this point, we might create a new branch called "igp_bgp" with these updated configurations._
_Similarly, we might add some services like L3VPN and VPLS and store the working configurations in a branch called "services_l3vpn_vpls"._
_We would end up with a repo with 3 branches: base_network, igp_bgp, services_l3vpn_vpls._


We have different stages of our network stored in an organized (versioned) way.

This also means that we can easily restore one of them.
A second script aims at loading a given existing branch into our network so to bring our network back to that known working state.

Wiki contents:

* [[Pre-requisites]]
* [[Github login]]
* [[Settings file]]
* [[Script usage]]