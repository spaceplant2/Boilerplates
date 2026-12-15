
# XDR Stack

# Contents
[Introduction](#introduction)  
[Credits](#credits)


## Introduction
One of my favorite projects has been building an XDR stack. Being able to self-host an security stack that is similar in capability to the best commercial deployments is pretty nifty. My stack consist of a firewall appliance, log monitoring, various enrichment services, 

## The Basics

### OPNSense Firewall
The firewall is our first line of defense, and OPNSense make this easy. 

### Graylog
Handles all the logs for the environment. Specific logs can be forwarded on for further processing as well.

### Wazuh
Endpoint monitoring and control. It can also take logs from the firewall in order to enhance correlations. Some helpful additions here: OSQuery, YARA Snort/Suricata, Velociraptor, and Netflows to name a few.

## Credits
[Wazuh](https://wazuh.com/)  
[SocFortress](https://www.socfortress.co/)  
[Rapid7](https://www.rapid7.com/)  
