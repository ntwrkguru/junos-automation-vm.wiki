# Overview
The purpose of this VM is to provide an environment to learn Junos Automation. All the hard work has been done. This VM is a stripped down version of Ubuntu running a very minimal LXDE and the Perl and Python tools from Juniper's github. All the dependencies for all of the libraries have been resolved. It's ready to start coding!

# Features
* Ubuntu 14.04.01 with LXDE
* Eclipse with SLAX plugin
* JUISE
* JSNAP
* Perl 5.18.2 with perl-netconf
* Python 2.7.6 with python-netconf
* Python Py EZ-NC
* Python SpaceEZ
* Local copy of Junoscriptorium
* git
* Virtual Machine Manager with a vMX instance pre-configured with 3 logical systems (R1, R2, R3)

# Getting Started
## Download
The VM is hosted on Google Drive as it exceeds the filesize limits of Github. Download it [here](http://goo.gl/hDcHLB).

## Installation
View the [[Installation|installation]] page.

# Usage
## Login Credentials
* Username: automation
* Password: automation
* sudo pw: automation

## vMX Credentials
* Username: automation
* Password: automation1

## SLAX project in Eclipse

1. Open Eclipse by clicking Start > Programming > Eclipse
2. Create a new project by clicking File > New > Other (or Ctrl+N)
3. Scroll down and expand SLAX Script Template Wizards
4. Click SLAX Script Template and follow the prompts

## JUISE
JUISE is installed and can be invoked by running the command `juise`.

## JSNAP
Junos Snapshot Administrator is installed and accessible from the home directory bu running the command `jsnap`.

## PyEZ
To use PyEZ, be sure to enable netconf ssh on the devices you wish to interact with:

`set system services netconf ssh`

Additionally, for Junos security devices, be sure you allow netconf to the zone.

## SpaceEZ
See usage information [https://github.com/Juniper/py-space-platform/wiki](here).

## Junoscriptorium
A copy of the Junoscriptorium is located in the home directory. /home/automation/Junoscriptorium/ To refresh the library copy and paste this in the shell or a terminal window:
`cd ~.source && git pull https://github.com/Juniper/junoscriptorium.git`

# References

* [juise](https://techwiki.juniper.net/Automation_Scripting/010_Getting_Started_and_Reference/JUISE)
* [JSNAP](https://techwiki.juniper.net/Automation_Scripting/010_Getting_Started_and_Reference)/Junos_Snapshot_Administrator)
* [libslax](https://github.com/Juniper/libslax)
* [Junos PyEZ](https://techwiki.juniper.net/Automation_Scripting/010_Getting_Started_and_Reference/Junos_PyEZ)
* [Junoscriptorium](https://github.com/Juniper/junoscriptorium)
* [Python](https://techwiki.juniper.net/Automation_Scripting/010_Getting_Started_and_Reference/Python)
* [Perl](https://techwiki.juniper.net/Automation_Scripting/010_Getting_Started_and_Reference/Perl)

# Support
Use the [issues tab](https://github.com/ntwrkguru/junos-automation-vm/issues).