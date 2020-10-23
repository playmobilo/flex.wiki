# Config

## rules.json
It contains the basic rules with ids and a short description about the role of the actual rule.
### rule 1
As the name of the rule shows (Forbidden communications between the SRC and DST device!) it should forbid all the communication between the source and destination devices.
### rule 2
While the **rule 1** was bidirectional, this rule says that only a specified source cannot send packets to the specified destination.
### rule 3
This simple rule allows the source device communication only in the local area network. Any other packet is forbidden which has the destination ip out of LAN.


## rule_type.json
For now, there is two rule types are defined:
### rule type 1
This type simple sends alert to the user if any of the rules are violated.
### rule type 2
This type completely forbids the communication according to the given rule and sends alert according to the violation.(by setting a firewall rule or something like this TODO)

## active_rule.json
A rule can be set by adding it to the active_rule.json file. For instance:  
   `"1":{"src_ip": "srcIP", #`  
	`"src_mac": "srcMAC",`  
	`"dst_ip": "dstIP",`  
	`"dst_mac": "dstMAC",`  
	`"rule": "1",`  
	`"rule_type": "1"`  
	`"alert_log":"/log/srcIP_alert_log.txt"`  
        `}`  

Where:
* **src_ip:** The IP address of the source device.
* **src_mac:** The MAC address of the source device.
* **dst_ip:** The IP address of the destination device.
* **dst_mac:** The MAC address of the source device.
* **rule:** A chosen rule ID from the _rules.json_ file.
* **rule_type:** A chosen rule_type ID from the _rule_type.json_ file.
* **alert_log:** You can set the file where the alert logs will be written.

## alert_type.json
This file contains the methods of the software can notify the user if any of the rule if violated. It also contains the users' data which are necessary for notifying  the user.

## config.json
The config.json file is the one which the software will process and will work accordingly. For now these attributes form the file:  
`{`  
  `"active_rules": [1,2,3,4],`  
  `"alert_type": [1,2]`  
`}`  
  
Where:  
* **active_rules:** The list of the rules which wants to be active. The data of the rule is loaded from _actice_rules.json_ according to the given ID. Multiple rules can be set at the same time.
* **alert_type:** The method which are available to notify the user. The data of a alert_type is loaded from _actice_rules.json_ according to the given ID. Multiple alert methods can be set at the same time.