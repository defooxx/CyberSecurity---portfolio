# Security Incident Analysis Using NIST Cybersecurity Framework

## Incident Scenario

The organization experienced a Denial-of-Service (DoS) attack that disrupted internal network services for approximately two hours. The attack occurred when a malicious actor sent a flood of ICMP packets into the organization’s network. This excessive traffic overwhelmed the network infrastructure and prevented legitimate internal traffic from accessing network resources.

During the incident, internal systems and employees were unable to access essential network services due to the large volume of ICMP requests. The incident response team quickly tried to patch it up by blocking incoming ICMP packets, temporarily taking non-critical network services offline and restoring critical services.

A post-incident investigation revealed that the attack happened through poorly configured firewall that allowed unrestricted ICMP traffic from external sources. This vulnerability enabled the attacker to flood the network with ICMP ping requests and successfully perform a Denial-of-Service attack.

To mitigate the immediate threat and strengthen network defenses, the network security team implemented several security controls, including rate limiting for ICMP traffic, IP verification to detect spoofed addresses, network monitoring software to detect abnormal traffic patterns and an IDS/IPS system to identify and filter suspicious ICMP activity.


### Identify 

The incident management team reviewed network logs, firewall configurations and system access policies to determine how the attack occurred. The investigation revealed that the firewall was not configured to limit ICMP traffic from external sources.

Because of this misconfiguration, a malicious actor was able to send a large number of ICMP packets into the network and overwhelm internal systems which caused disruption in service.

### Protect

To strengthen the organization’s security posture and prevent similar attacks in the future, several Security Hardening were implemented:
	•	Firewall rules were updated to limit the rate of incoming ICMP packets.
	•	Source IP address verification was enabled on the firewall to detect spoofed IP addresses.
	•	Network security policies were reviewed and improved to ensure proper firewall configurations.
	•	Security awareness training was recommended for IT staff to reinforce secure configuration practices.

### Detect 

  To improve detection of unethical network behavior, the organization implemented new monitoring capabilities:
	•	Network monitoring software was deployed to identify unusual traffic patterns.
	•	An Intrusion detection system (IDS) was implemented to monitor network traffic and alert the security team of suspicious activity.
	•	Firewall logging was enabled to record incoming network traffic for future investigations.

### Respond 

  During the attack, the incident response team took immediate action to contain the threat:
	•	Incoming ICMP packets were blocked.
	•	Non-critical network services were temporarily taken offline to reduce system load.
	•	Critical services were restored to maintain business operations.
	•	The security team analyzed firewall logs and network traffic to identify the cause of the incident.

### Recover 

After the attack was contained, the organization focused on restoring normal network operations. Critical network services were brought back online and system configurations were updated to prevent future vulnerabilities.

The organization also reviewed incident response procedures and implemented additional monitoring tools to improve readiness for future security incidents.

### Reflection / Notes 

This incident demonstrates the importance of proper firewall configuration and network monitoring. Without proper configuration, appropriate traffic filtering and detection systems, attackers can exploit network vulnerabilities to disrupt services.

Implementing rate-limiting, Intrusion detection systems and improved monitoring helps strengthen the organization’s defense against denial-of-service attacks.

