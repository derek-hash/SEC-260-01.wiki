# Objective

* To successfully set up and configure a web server on Rocky Linux using Apache/HTTPD and verify its functionality via command-line tools.

Steps Completed

1. Initial Setup

* Logged into vCenter and selected a VM.

* Edited VM settings to ensure the network adapter was set to WAN.

* Powered on the VM and logged in using the provided default credentials.

* Changed the root password using the passwd command.

* Updated the system hostname to my first name with:

     * ### hostnamectl set-hostname FirstName

* Verified changes by exiting the session and logging in again.

2. Installing Apache/HTTPD

     * ### Ran ip addr to confirm an IPv4 address was assigned.

* Checked internet connectivity with:

     * ### ping -c1 google.com

Installed Apache/HTTPD:

     * ### dnf install -y httpd

Enabled, started, and checked the status of Apache in a single line:

     * ### systemctl enable httpd && systemctl start httpd && systemctl status httpd | grep -i "active"

Allowed HTTP traffic through the firewall:

     * ### firewall-cmd --permanent --add-port=80/tcp
     * ### firewall-cmd --reload
     * ### firewall-cmd --query-port=80/tcp

3. Testing the Web Server

Verified that Apache was running by using:

     * ### curl -s http://Your_IP_Here | grep -i "powered by rocky linux"

The output confirmed the presence of the default test page.

Installed additional packages to use the Lynx web browser:

     * ### dnf install -y dnf-plugins-core epel-release
     * ### dnf config-manager --set-enabled powertools
     * ### dnf update -y
     * ### dnf install -y lynx

Launched Lynx to view the default test page:

     * ### lynx http://Your_IP_Here

***
Issues Encountered

Problem: Initially, none of the commands worked correctly, and I couldn’t get the server running as expected.

Root Cause: I mistakenly used the sys VMs instead of the required sec VMs for this assignment. This caused network and configuration issues, leading to failed installations and connectivity errors.

Resolution: Once I realized my mistake, I switched to the correct sec VMs and repeated the setup steps. Everything worked as intended.

Lesson Learned:

Always double-check the correct VM environment before starting an assignment.

Proper configuration depends on using the appropriate system with the correct network settings.

Effective troubleshooting starts with verifying the basics (e.g., VM type, network connectivity).

***
Despite the initial setback, I successfully configured a Rocky Linux web server and gained valuable troubleshooting experience.