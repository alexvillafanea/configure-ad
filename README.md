<p align="center">
<img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo"/>
</p>

<h1>On-premises Active Directory Deployed in the Cloud (Azure)</h1>
This walkthrough shows how I built an on-premises style Active Directory environment inside Azure virtual machines. I set up a Windows Server domain controller for <b>alexsdomain.com</b>, joined a Windows 10 client to the domain, organized it with Organizational Units, created users with PowerShell, and used security groups to control access to a shared folder.<br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute, Virtual Networks)
- Remote Desktop (QuickRemote RDP on macOS)
- Active Directory Domain Services (AD DS)
- DNS
- PowerShell

<h2>Operating Systems Used </h2>

- Windows Server 2022 (Domain Controller)
- Windows 10 (client-1)

<h2>High-Level Deployment and Configuration Steps</h2>

- Create the Domain Controller and client-1 virtual machines in the same Azure Virtual Network
- Give the Domain Controller a static private IP and allow ping through its firewall
- Install Active Directory Domain Services and promote the server to a domain controller for alexsdomain.com
- Point client-1's DNS to the Domain Controller and join it to the domain
- Create Organizational Units, users and security groups, and move client-1 into the _CLIENTS OU

<h2>Deployment and Configuration Steps</h2>

<h3>Step 1: Create the Domain Controller VM</h3>
<p>
In the Azure portal, go to <b>Virtual Machines</b> and click <b>Create → Azure virtual machine</b>. Create a new resource group named <b>ActiveDirectory</b>, name the VM <b>ActiveDirectoryTest</b>, pick the <b>East US</b> region, and choose the <b>Windows Server 2022 Datacenter</b> image. Set a username and password, then click <b>Review + create</b>. Azure creates a new Virtual Network for it automatically. This VM becomes the Domain Controller.
</p>
<p>
When it finishes deploying, open the VM and go to <b>Networking → Network interface → IP configurations</b>. Click the IP configuration, change the private IP from <b>Dynamic</b> to <b>Static</b>, and click <b>Save</b>. The Domain Controller now keeps the same private IP address every time it restarts. This matters because the client will use this IP address for DNS.
</p>
<p>
To confirm, I logged into the Domain Controller and ran <code>ipconfig /all</code>. The screenshot shows host name <b>ActiveDirectory</b>, primary DNS suffix <b>alexsdomain.com</b>, and IPv4 address <b>10.0.0.4</b>.
</p>
<p>
<img src="images/02-dc-ipconfig.png" height="80%" width="80%" alt="ipconfig /all on the Domain Controller showing IP 10.0.0.4"/>
</p>
<br />

<h3>Step 2: Create the client-1 VM</h3>
<p>
Create a second VM named <b>client-1</b> using a <b>Windows 10</b> image. Use the <b>same resource group (ActiveDirectory), region (East US) and Virtual Network</b> as the Domain Controller so the two machines can talk to each other. When it's done, Azure assigns client-1 the private IP <b>10.0.0.5</b>.
</p>
<p>
The Virtual machines page in the screenshot shows both <b>ActiveDirectoryTest</b> and <b>client-1</b> in the ActiveDirectory resource group in East US. When I'm not using them, I stop them (Status: <b>Stopped (deallocated)</b>) so they don't run up Azure charges.
</p>
<p>
<img src="images/01-azure-vms.png" height="80%" width="80%" alt="Azure Virtual machines list showing ActiveDirectoryTest and client-1"/>
</p>
<br />

<h3>Step 3: Test connectivity between the two VMs</h3>
<p>
Connect to client-1 with Remote Desktop and run <code>ping 10.0.0.4 -t</code> in Command Prompt. At first the pings time out because the Windows firewall on the Domain Controller blocks them. To fix this, connect to the Domain Controller, press <b>Windows + R</b>, type <code>wf.msc</code>, and press <b>Enter</b> to open <b>Windows Defender Firewall with Advanced Security</b>. Click <b>Windows Defender Firewall Properties</b>, set the firewall state on the <b>Domain Profile</b> tab to <b>Off</b>, and click <b>OK</b>. On client-1 the pings start getting replies, which confirms the machines can reach each other.
</p>
<p>
The screenshot shows <b>Domain Profile is Active – Windows Defender Firewall is off</b>, while the Private and Public profiles stay on. That only opens up traffic inside the domain. In a real company you'd create specific allow rules instead of turning the profile off. This is a lab shortcut.
</p>
<p>
<img src="images/03-firewall.png" height="80%" width="80%" alt="Windows Defender Firewall with Domain Profile turned off"/>
</p>
<br />

<h3>Step 4: Install Active Directory and create the domain</h3>
<p>
On the Domain Controller, open <b>Server Manager → Manage → Add Roles and Features</b>. Click <b>Next</b> until you reach Server Roles, check <b>Active Directory Domain Services</b>, and click <b>Install</b>. When it's done, click the yellow flag at the top of Server Manager and choose <b>Promote this server to a domain controller</b>. Select <b>Add a new forest</b>, enter <b>alexsdomain.com</b> as the root domain name, set a DSRM password, and finish the wizard. The server restarts. After that, log back in as <b>alexsdomain.com\username</b>.
</p>
<p>
To verify, open <b>Server Manager → Tools → Active Directory Users and Computers</b>, expand <b>alexsdomain.com</b>, and click <b>Domain Controllers</b>. The screenshot shows the server listed with DC Type <b>GC</b> (Global Catalog) in <b>Default-First-Site-Name</b>, which confirms it was promoted to a domain controller.
</p>
<p>
<img src="images/04-domain-controllers.png" height="80%" width="80%" alt="Domain Controllers OU showing the server as a Global Catalog"/>
</p>
<br />

<h3>Step 5: Point client-1's DNS to the Domain Controller and join the domain</h3>
<p>
In the Azure portal, open client-1 and go to <b>Networking → Network interface → DNS servers</b>. Choose <b>Custom</b>, enter the Domain Controller's private IP <b>10.0.0.4</b>, and click <b>Save</b>, then restart client-1 from the portal. Without this step client-1 can't find the domain.
</p>
<p>
Log back into client-1 and run <code>ipconfig /all</code>. The screenshot below shows <b>DNS Servers: 10.0.0.4</b>, so client-1 is now using the Domain Controller for DNS. Running <code>nslookup alexsdomain.com</code> returns <b>10.0.0.4</b>, which confirms client-1 can resolve the domain name.
</p>
<p>
To join the domain, right-click <b>Start → System → Rename this PC (advanced) → Change</b>, select <b>Domain</b>, type <b>alexsdomain.com</b>, and enter the domain admin credentials. client-1 restarts as a member of the domain.
</p>
<p>
<img src="images/ssrtyw.png" height="80%" width="80%" alt="ipconfig and nslookup on client-1 showing DNS pointed to the Domain Controller"/>
</p>
<br />

<h3>Step 6: Create Organizational Units and move client-1 into _CLIENTS</h3>
<p>
On the Domain Controller, open <b>Server Manager → Tools → Active Directory Users and Computers</b>. Right-click <b>alexsdomain.com → New → Organizational Unit</b> and create <b>_ADMINS</b>, <b>_CLIENTS</b>, <b>_EMPLOYEES</b> and <b>_Groups</b>. In _ADMINS, create a user named <b>jane_admin</b> and add it to the <b>Domain Admins</b> group (right-click the user, then <b>Add to a group → Domain Admins</b>). From then on, I logged into the Domain Controller as <b>alexsdomain.com\jane_admin</b>. You can see the <code>C:\Users\jane_admin</code> prompt in the Step 1 screenshot.
</p>
<p>
Next, open the <b>Computers</b> folder, where client-1 lands after joining the domain. Drag <b>client-1</b> into the <b>_CLIENTS</b> OU. In the screenshot below, the _CLIENTS OU is selected and client-1 is listed as a <b>Computer</b> object, which confirms the domain join worked and the computer is organized in the right place.
</p>
<p>
<img src="images/srly.png" height="80%" width="80%" alt="Active Directory Users and Computers showing client-1 in the _CLIENTS OU"/>
</p>
<br />

<h3>Step 7: Create users with PowerShell and allow them to log in</h3>
<p>
On client-1, go to <b>System → Remote Desktop → Select users that can remotely access this PC</b>, click <b>Add</b>, type <b>Domain Users</b>, and click <b>OK</b>. Now any domain user can log into client-1 with Remote Desktop.
</p>
<p>
On the Domain Controller, open <b>PowerShell ISE as Administrator</b>, paste in a script that creates user accounts, and click <b>Run</b>. The script fills the <b>_EMPLOYEES</b> OU with new users. To test, I logged into client-1 as one of the generated users, <b>bab.tan</b> (you can see that login in the Step 5 screenshot, at the <code>C:\Users\bab.tan</code> prompt).
</p>
<p>
The screenshot shows the <b>_EMPLOYEES</b> OU in Active Directory Users and Computers filled with the accounts the script created, such as <b>bab.tan</b>, <b>baba.veke</b> and <b>bac.guno</b>. Each one is a <b>User</b> object that can log into any domain-joined computer.
</p>
<p>
<img src="images/05-employees.png" height="80%" width="80%" alt="_EMPLOYEES OU filled with users created by the PowerShell script"/>
</p>
<br />

<h3>Step 8: Create a security group to control access</h3>
<p>
In Active Directory Users and Computers, right-click the <b>_Groups</b> OU and choose <b>New → Group</b>. Name it <b>ACCOUNTANTS</b>, keep the scope set to <b>Global</b> and the type to <b>Security</b>, and click <b>OK</b>. The screenshot below shows the ACCOUNTANTS security group in _Groups.
</p>
<p>
I then made a shared <b>accounting</b> folder on the Domain Controller. In the folder's <b>Properties → Sharing → Share</b>, I gave the ACCOUNTANTS group <b>Read/Write</b> access. A user outside the group got an access error when they tried to open the folder. After I added that user to ACCOUNTANTS (right-click the group, then <b>Properties → Members → Add</b>) and they logged off and back on, they could open it. Using groups like this makes it easy to control who can reach sensitive files.
</p>
<p>
<img src="images/ssppl.png" height="80%" width="80%" alt="ACCOUNTANTS security group in the _Groups OU"/>
</p>
<br />

<h2>Problems I Ran Into</h2>

- <b>Ping timed out from client-1 to the Domain Controller.</b> The Windows firewall on the Domain Controller blocked the traffic. I turned off the Domain Profile firewall (Step 3).
- <b>Access denied on the accounting folder.</b> The user wasn't in the ACCOUNTANTS group yet. After I added them, they had to log off and back on for the new permissions to take effect.

<h2>What I Learned</h2>

- How a domain controller, DNS and a client machine work together
- Why the client's DNS has to point to the domain controller before it can join a domain
- How OUs keep users, computers and groups organized
- How security groups make access control easier to manage than setting permissions for each user
