| **Category**                                                                                                               | **Applications**                                                       |
| -------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| [Web Content Management](https://enlyft.com/tech/web-content-management)                                                   | Joomla, Drupal, WordPress, DotNetNuke, etc.                            |
| [Application Servers](https://enlyft.com/tech/application-servers)                                                         | Apache Tomcat, Phusion Passenger, Oracle WebLogic, IBM WebSphere, etc. |
| [Security Information and Event Management (SIEM)](https://enlyft.com/tech/security-information-and-event-management-siem) | Splunk, Trustwave, LogRhythm, etc.                                     |
| [Network Management](https://enlyft.com/tech/network-management)                                                           | PRTG Network Monitor, ManageEngine Opmanger, etc.                      |
| [IT Management](https://enlyft.com/tech/it-management-software)                                                            | Nagios, Puppet, Zabbix, ManageEngine ServiceDesk Plus, etc.            |
| [Software Frameworks](https://enlyft.com/tech/software-frameworks)                                                         | JBoss, Axis2, etc.                                                     |
| [Customer Service Management](https://enlyft.com/tech/customer-service-management)                                         | osTicket, Zendesk, etc.                                                |
| [Search Engines](https://enlyft.com/tech/search-engines)                                                                   | Elasticsearch, Apache Solr, etc.                                       |
| [Software Configuration Management](https://enlyft.com/tech/software-configuration-management)                             | Atlassian JIRA, GitHub, GitLab, Bugzilla, Bugsnag, Bitbucket, etc.     |
| [Software Development Tools](https://enlyft.com/tech/software-development-tools)                                           | Jenkins, Atlassian Confluence, phpMyAdmin, etc.                        |
| [Enterprise Application Integration](https://enlyft.com/tech/enterprise-application-integration)                           | Oracle Fusion Middleware, BizTalk Server, Apache ActiveMQ, etc.        |
```ad-resources
[Enlyft | Actionable B2B Marketing Intelligence](https://enlyft.com/tech/)
```

#### Nmap - Web Discovery

We start with our enumeration with identifying potential running services and open ports using `nmap`

```sh
nmap -p 80,443,8000,8080,8180,8888,10000 --open -oA web_discovery -iL scope_list
```

We might find an enormous amount of hosts running services on ports 80 and 443. Checking these results in a large environment is very time-consuming.
Several tools exist that can greatly assist in this process. Such as:

```ad-resources
[EyeWitness](https://github.com/FortyNorthSecurity/EyeWitness) and [Aquatone](https://github.com/michenriksen/aquatone)
```

Both of these tools can be fed raw `Nmap` XML scan output (`Aquatone` can also take `Masscan` XML; `EyeWitness` can take Nessus XML output) and be used to quickly inspect all hosts running web applications and take screenshots of each. 
## Initial Enumeration

```sh
sudo nmap --open -sV 10.129.201.50
```

## Using EyeWitness

We can run the default `--web` option to take screenshots using the Nmap XML output from the discovery scan as input

```sh
eyewitness --web -x web_discovery.xml -d inlanefreight_eyewitness
```

## Using Aquatone

```ad-resources
`Aquatone` is currently under active development in a new [fork](https://github.com/shelld3v/aquatone), focusing on improvements and feature enhancements. Refer to the installation guide provided in the repository.
```

```sh
cat web_discovery.xml | ./aquatone -nmap
```


