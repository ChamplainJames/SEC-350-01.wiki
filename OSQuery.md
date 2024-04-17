# What is OSQuery?
*  OSQuery operates using agents installed on the systems you want to monitor or query. These agents run in the background and collect system information.OSQuery represents system information as virtual tables. These tables are similar to database tables and contain structured data about different aspects of the operating system, such as processes, users, network connections, hardware, and more. Users interact with OSQuery by writing SQL queries to retrieve information from these virtual tables. For example, you can write a query to list all running processes, identify network connections, check file integrity, or monitor system logs. OSQuery is designed to work across multiple operating systems, including Linux, macOS, Windows, and FreeBSD. This cross-platform support allows users to use the same interface and queries regardless of the underlying operating system.
# Installation
* export OSQUERY_KEY=1484120AC4E9F8A1A577AEEE97A80C63C9D8B80B
* sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys $OSQUERY_KEY
* sudo add-apt-repository 'deb [arch=amd64] https://pkg.osquery.io/deb deb main'
* sudo apt-get update -y
* sudo apt-get install osquery
# Issues and Troubleshooting
* Integrating with Wazuh