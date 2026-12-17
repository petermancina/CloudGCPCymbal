<h1>Incident Response to a Data Breach on Google Cloud Platform (GCP)</h1>


<h2>Description</h2>
This walk-through demonstrates how to run incident response to a data breach in a major global company's Virtual Private Cloud (VPC) on Google Cloud Platform (GCP). It demonstrates how to contain the incident, prevent further breaches through the same vulnerable pathways, and how to recover compromised, malware-infected virtual machines (VMs). I completed this simulation on GCP as my capstone project in the Google Cloud Cybersecurity certificate training program created by Google Cloud and taught by Google Cloud Security staff. In this walk-through, I use Google Cloud Security Command Center to conduct a PCI DSS compliance scan of my Virtual Private Cloud (VPC) virtual machine instances, storage buckets, and virtual private network (VPN) firewall rules to examine misconfigurations that led to the breach. I then stop and tear down a virtual machine that was infected with malware during the incident and restore it from a last-known-clean VM snapshot (a backup of the same virtual server). I remediate various high risk vulnerabilities on the restored VM, close off public access to a storage bucket exposed to the public internet, and set uniform policies on the bucket. Finally, I restrict access to the VPC by creating more narrow firewall SSH and RDP allow-rules that are auditable through enabled logging. While this is a simulated scenario, the project takes place in a live VPC on GCP, and all activities make use of real GCP security, configuration, and architectural deployment tools in the Google Cloud Console and Security Command Center.

<h2>Scenario</h2>
I am a junior cloud security analyst at Cymbal Retail (CR), a fictitious market powerhouse with 170 physical stores and an online platform across 28 countries. CR reported $15 billion in revenue the prior year, and employs 80,400 employees across the world. One morning, the security team detects unusual activity within their systems. Further investigation into this activity quickly reveals that the company has suffered a massive security breach across its applications, networks, systems, and data repositories. Attackers gained unauthorized access to sensitive customer information, including credit card data, and personal details. This incident requires immediate attention and thorough investigation. 

<h2>Incident Response Activities</h2>

<h3>Step 1: Gather and Analyze the Available Information</h3>

The first thing I do is login to the company's Google Cloud Console for the VPC.

<p align="center">
<br/>
<img src="https://i.imgur.com/M1aABKq.png" height="100%" width="100%" alt="Google Cloud Console image"/>
</p>


<h3>1a. Check the VPC Risk Misconfigurations List</h3>

I then navigate to the Security Command Center to look at the risk exposure of this VPC in <b>Risk -> Misconfigurations</b> and see that there are high risk misconfiguration findings in the Firewall, a compute instance (a virtual machine/server), and a storage bucket. 

<p align="center">
<br/>
<img src="https://i.imgur.com/8z9ItAF.png" height="80%" width="80%" alt="Misconfigurations table"/>
</p>

While there are also medium- and low-level findings, I want to hone in on the high-level findings first since that is likely the source of the unauthorized incursion into our VPC. 

<h3>1b. Run a PCI DSS Compliance Scan</h3>

Also, since this attacker accessed systems that included credit card information of our customers, I am going to run a PCI DSS compliance scan and see where the VPC is out of compliance. PCI DSS stands for Payment Card Industry Data Security Standard and sets out various requirements for our company to securely handle customer payment-card information.

To do this in the Google Cloud Security Command Center, I click on the <b>Security menu</b>, then <b>Compliance</b>, and then in the <b>PCI DSS 3.2.1</b> tile, I click <b>View details</b>.

<p align="center">
<br/>
<img src="https://i.imgur.com/gk6J3dA.png" height="100%" width="100%" alt="PCI DSS compliance scan graph"/>
</p>

<p align="center">
<br/>
<img src="https://i.imgur.com/yREcEko.png" height="100%" width="100%" alt="PCI DSS findings list"/>
</p>

I filter the findings by clicking on the <b>Findings</b> column so all non-compliant findings filter to the top.

I then expand each of the <b>non-compliant</b> findings so I can see more detail.

<p align="center">
<br/>
<img src="https://i.imgur.com/yXolXpY.png" height="100%" width="100%" alt="PCI DSS findings expanded"/>
</p>

<p align="center">
<br/>
<img src="https://i.imgur.com/kXaOK1t.png" height="100%" width="100%" alt="PCI DSS findings expanded 2"/>
</p>

Here I see that there are some logging issues we need to deal with, that there are some firewall rules that are allowing all IP addresses, including from the public internet, to use Remote Desktop Protocol (RDP) and Secure Shell (SSH) (ports 3389 and 22) to access our VPC, there are some roles that haven't been properly restricted to least privileges, and there isn't an appropriate firewall rule generally denying all traffic that hasn't been explicitly allowed to leave our network (a catch-all egress deny rule). From this, I'm already thinking that the RDP and SSH exposure, which allows users to take control of a machine from a remote location is the likely culprit for how the attackers got in. They probably brute forced one of those (tried millions of passwords with a password hacking tool to log in) and I need to close off all access to those ports for anyone who is not in our admin and security teams.


<h3>1c. Get Detail on the High Risk Misconfigurations</h3>

Now that I have a sense of what is listed in the PCI DSS report, I will turn back to get more detail on the three high-level misconfiguration issues in the VPC: the storage bucket, the compute instance (VM), and the firewall. 

<h4>Storage Bucket</h4>

First, I'll take a look at the storage bucket issues. In the Security Command Center, I go to <b>Findings</b>, and in the <b>Quick filters</b> panel, in the <b>Resource Type</b> section, I check the box <b>Google Cloud storage bucket</b>. There I see three entries - <b>Public bucket ACL</b> which means our storage bucket with our internal data is open for anyone on the internet to access (Yikes!!); <b>Bucket policy only disabled</b> (no one has set a policy to restrict access to this bucket); and <b>Bucket logging disabled</b>, so we have no way of tracking any activities on this bucket. This could have been our oversight in setting up this storage bucket or the attacker may have disabled logging so that their activities were not documented as they stole our internal data.

<p align="center">
<br/>
<img src="https://i.imgur.com/sAUdwjf.png" height="100%" width="100%" alt="Storage Bucket misconfigurations list"/>
</p>

<h4>Bucket Remediation Plan</h4>

One thing is for sure, I need to remove public access to our internal data by disabling public bucket access, and I need to set a uniform bucket level access policy to enforce that rule for all objects in the bucket so this type of data breach can't happen again.

<h4>Compute Instance (VM)</h4>

Next, I will look at the details about the misconfigured compute instance (the VM server). In the same console, I just unclick the <b>Google Cloud storage bucket</b> check in the <b>Resource Type</b> section of the <b>Quick filters</b> panel, and now check the box next to <b>Google compute instance</b>. 

<p align="center">
<br/>
<img src="https://i.imgur.com/6TLGaWL.png" height="100%" width="100%" alt="Compute Instance misconfigurations list"/>
</p>

In the Resource display name, I see that the problematic VM is <b>cc-app-01</b>, and it looks like it reached out to a bad web domain hosting malware and got infected. It also doesn't have secure boot enabled so if it is booted up, the system doesn't check if the code that it is booting is authorized, so malware can load at boot-time, compromising the VM. It's also using a default service account that has a wide range of access rather than a more restricted scope of privileges. The VM is using a public IP address, allowing external actors to directly access it, and it has full access to all Google Cloud APIs.

<h4>VM Remediation Plan</h4>

I need to tear this malware-ridden VM down, restore it from a recent clean snapshot (backup) from before it was infected, set up secure boot, remove its public IP address, and modify its configurations to restrict its permissions and access to it. 

<h4>Firewall</h4>

Lastly, I'll look at the details of the Firewall misconfigurations that Security Command Center found. I go back to the Findings page, uncheck <b>Google compute instance</b> and this time, check the box next to <b>Google compute firewall</b>. I also will take a look at findings from the last 30 days with this one, by changing the <b>Time Range field</b>.

<p align="center">
<br/>
<img src="https://i.imgur.com/HbZprra.png" height="100%" width="100%" alt="Firewall misconfigurations"/>
</p>

Here I see again what I saw in the PCI DSS report - SSH and RDP are open to any IP address in our VPC over the internet, and I also see that firewall rule logging is disabled, so there's no record of which firewall rules have been applied and what traffic has been allowed or denied into our VPC. 

<h4>Firewall Remediation Plan</h4>

I need to restrict SSH and RDP access so no unauthorized actors from the internet can use these protocols to break into our VPC and take control of our VMs. I also need to enable logging to see what external IPs are trying to break in. 

<h3>Step 2: Contain, Restore, Eradicate</h3>

<h3>Contain</h3>

Now that I know where the malware is, I can contain it by stopping the infected VM from running. In the Google Cloud Console, in the <b>Navigation menu</b>, I select <b>Compute Engine</b>, and then <b>VM instances</b> where I can view a list of the VMs in my VPC. There I see the infected <b>cc-app-01</b>.

<p align="center">
<br/>
<img src="https://i.imgur.com/f2qbT73.png" height="100%" width="100%" alt="VM instances list"/>
</p>

I check-mark the filter box next to the cc-app-01 and click on the <b>Stop</b> button.

<p align="center">
<br/>
<img src="https://i.imgur.com/Utr5qkM.png" height="100%" width="100%" alt="Stopping the infected VM"/>
</p>

In the Stop warning box, I then click <b>Stop</b> again.

<p align="center">
<br/>
<img src="https://i.imgur.com/m2G7aRQ.png" height="100%" width="100%" alt="Stop warning box"/>
</p>

After a few minutes, Google Cloud Console notifies me that the VM instance has been stopped.

<p align="center">
<br/>
<img src="https://i.imgur.com/KeHycFZ.png" height="100%" width="100%" alt="VM list with infected instance stopped"/>
</p>

<h3>Restore</h3>

Since the malware is only affecting that one VM, it is now safe to spin up a clean version of the cc-app-01 VM from a recent backup, a snapshot.

To do this, I click on the button <b>+ Create instance</b>.

<p align="center">
<br/>
<img src="https://i.imgur.com/4ptOAph.png" height="100%" width="100%" alt="Create instance button"/>
</p>

I then give the clean recovery VM the name <b>cc-app-02</b> to distinguish it from the infected VM that is stopped in my VM instances list.

<p align="center">
<br/>
<img src="https://i.imgur.com/NqLP8fm.png" height="100%" width="100%" alt="Give unique name to recovered instance"/>
</p>

Under Machine type, I select a <b>Shared-core, e2-medium</b>.

<p align="center">
<br/>
<img src="https://i.imgur.com/eVmRzIr.png" height="100%" width="100%" alt="VM type"/>
</p>

Rather than spinning up this new VM with a new and empty Linux Debian image, now I identify the snapshot to recover to this VM by clicking on <b>OS and Storage</b> and then <b>Change</b>. I select the <b>Snapshots</b> tab and then in the <b>Snapshot</b> drop-down menu, I select <b>cc-app01-snapshot</b>, and then click <b>Select</b>.

<p align="center">
<br/>
<img src="https://i.imgur.com/56fbo40.png" height="100%" width="100%" alt="Choosing a VM snapshot to restore"/>
</p>

I see that cc-app01-snapshot is now designated on what was the Image line, but which is now the Snapshot line (below).

<p align="center">
<br/>
<img src="https://i.imgur.com/IXFXqAn.png" height="60%" width="60%" alt="Snapshot is now listed in image place"/>
</p>

In the Networking section, I now assign the cc tag to this VM so that later when changing those overly permissive SSH and RDP firewall rules, I can make an allow rule that restricts SSH and RDP access to this target VM only by certain administrators. 

<p align="center">
<br/>
<img src="https://i.imgur.com/axp8W0m.png" height="100%" width="100%" alt="Assigning the cc tag to the VM"/>
</p>

I will now make sure that this restored VM is not assigned a public IP address that anyone from the internet can send packets to, so I expand the <b>External IPv4 address</b> drop-down menu and select <b>None</b>.

<p align="center">
<br/>
<img src="https://i.imgur.com/hCyji03.png" height="100%" width="100%" alt="Removing public IP address"/>
</p>

To assign it a more restricted service account, I change the account from default to a more tailored user service account, in this simulation, the <b>Qwiklabs User Service Account</b>. 

<p align="center">
<br/>
<img src="https://i.imgur.com/CfbpTby.png" height="100%" width="100%" alt="Using a more restricted service account"/>
</p>

I then click Create and see the new VM cc-app-02 in the VM Instances list below the stopped, infected cc-app-01 VM. 

<p align="center">
<br/>
<img src="https://i.imgur.com/DxB2tSc.png" height="100%" width="100%" alt="VM instances list with restored VM"/>
</p>

To enable secure boot on the restored VM, I stop it.

<p align="center">
<br/>
<img src="https://i.imgur.com/xYoU6Nq.png" height="100%" width="100%" alt="Stopping restored VM"/>
</p>

And then I click on the cc-app-02 link in the VM instances list.

<p align="center">
<br/>
<img src="https://i.imgur.com/Ikk1vX7.png" height="100%" width="100%" alt="Click on the cc-app-02 link"/>
</p>

That takes me to the cc-app-02 instance page, where I click <b>Edit</b>.

<p align="center">
<br/>
<img src="https://i.imgur.com/Y1qocN8.png" height="100%" width="100%" alt="Click edit on the VM page"/>
</p>

And then I scroll down to the Security and Access section where I see <b>Turn on Secure Boot</b> is unchecked.

<p align="center">
<br/>
<img src="https://i.imgur.com/lzYcd9V.png" height="60%" width="60%" alt="Unchecked Turn on Secure Boot"/>
</p>

I check the box next to <b>Turn on Secure Boot</b> and click <b>Save</b>.

<p align="center">
<br/>
<img src="https://i.imgur.com/nNQAnLw.png" height="60%" width="60%" alt="Check the Turn on Secure Boot box"/>
</p>

With Secure Boot enabled, I restart the restored cc-app-02 VM by checking the box next to cc-app-02 and clicking <b>Start/Resume</b>.

<p align="center">
<br/>
<img src="https://i.imgur.com/yZt6kMH.png" height="60%" width="60%" alt="Restart the restored VM"/>
</p>


<h3>Eradicate</h3>

Once the clean, restored instance is up, running, and validated following a secure boot process, it is safe to delete the infected instance, cc-app-01. I uncheck the box next to cc-app-02, check the box next to cc-app-01, click on the <b>three (more) dots</b> in the <b>Connect</b> column on the cc-app-01 line, and click <b>Delete</b>.

<p align="center">
<br/>
<img src="https://i.imgur.com/oFRSz2H.png" height="100%" width="100%" alt="Click on the three dots to delete"/>
</p>

I can see now that the infected app has been deleted from my VM instances list.

<p align="center">
<br/>
<img src="https://i.imgur.com/rE5pH7Y.png" height="100%" width="100%" alt="Infected app has been deleted"/>
</p>

<b>Note:</b> In a real data breach concerning customer credit card information, we would want to preserve the evidence of the malware found on the VM and conduct static or dynamic analysis of it. We would also conduct digital forensics to see if anything can be gleaned about the attacker. This was a crime where customer credit card information was stolen and this VM is evidence. For the purpose of this lab walk-through and demonstrating the concept of VM immutability, the ease of eradicating malware and restoring VMs from snapshots, this walk-through does not examine the evidence preservation, chain-of-custody, or digital forensics processes.

<h3>Step 3: Harden the Exposed Cloud Storage Bucket</h3>

I can now make sure that Cymbal Retail's internal data can't be accessed from the public internet by turning on the public access prevention feature on our exposed storage bucket and by setting a uniform bucket-level access control policy. 

First thing that I do is navigate to the storage buckets page by using the Google Cloud Console's navigation menu, clicking on <b>Cloud Storage</b>, and then <b>Buckets</b>. This will show me a list of the buckets in Cymbal Retail's Google Cloud VPC. 

<p align="center">
<br/>
<img src="https://i.imgur.com/YoIrSuW.png" height="100%" width="100%" alt="Storage buckets list"/>
</p>

I click on the misconfigured bucket name link which opens the bucket's page.

<p align="center">
<br/>
<img src="https://i.imgur.com/wvvcY8q.png" height="100%" width="100%" alt="Click on bucket name link"/>
</p>

Inside of this publicly accessible bucket is a CSV file named myfile.csv - this is an artifact of the attack and contains the sensitive information that was dumped by the malicious attacker. 

To close off access to this bucket so that members of the public internet cannot access its contents, I click on the <b>Permissions</b> tab and then in the <b>Public Access</b> tile, I click on <b>Prevent public access</b>.

<p align="center">
<br/>
<img src="https://i.imgur.com/o7b9xwJ.png" height="100%" width="100%" alt="Click on Prevent public access"/>
</p>

This opens a confirm box where I then click <b>Confirm</b>.

<p align="center">
<br/>
<img src="https://i.imgur.com/6oX9klI.png" height="100%" width="100%" alt="Click on Confirm in the confirm box"/>
</p>

Next, I change the manner in which the access policy is applied to the bucket. It is currently set to <b>Fine Grained</b> which is for setting individual policies for individual objects in the bucket. I want to change it to <b>Uniform</b> so that the restricted access policy applies at the bucket-level to the bucket as a whole and to all objects inside it. 

<p align="center">
<br/>
<img src="https://i.imgur.com/rS5cfpA.png" height="60%" width="60%" alt="Click on Uniform radio button"/>
</p>

I also want to restrict which authenticated users have access to the bucket and its contents. Currently, allUsers are listed as principals of the bucket but really, only certain groups in Cymbal Retail should have access to this bucket. 

To do that, I find the allUsers line in the Bucket details Permissions list, check the box next to the <b>allUsers</b> principal and the <b>edit pencil</b> on that line next to the Inheritance column.

<p align="center">
<br/>
<img src="https://i.imgur.com/JgEV2kT.png" height="100%" width="100%" alt="Click on allUsers in the bucket Permissions list"/>
</p>

In the edit page that opens, to the right of the Storage Legacy Bucket Reader role, I click the <b>trash can icon</b> to delete the role and then I click <b>Save</b>.

<p align="center">
<br/>
<img src="https://i.imgur.com/MpBCVkt.png" height="60%" width="60%" alt="Delete allUsers role"/>
</p>

I then check to see that the <b>allUsers</b> Principal has been removed from the bucket Permissions list while others who should have access to the bucket are still on the list.

<p align="center">
<br/>
<img src="https://i.imgur.com/GrPmjFP.png" height="100%" width="100%" alt="allUsers has been removed from Permissions"/>
</p>

<h3>Step 4. Harden the Firewall</h3>

I can now finish the hardening remediation plan by limiting port access for RDP and SSH only to our Google Cloud Identity-Aware Proxy address range which is 35.235.240.0/20. This rule will also restrict RDP and SSH access to only machines in the "cc" tag group (which includes our restored VM cc-app-02). 

To get to the misconfigured VPC Firewall rules, I go to the Google Cloud Console's Navigation menu, then I click on <b>VPC network</b>, and then <b>Firewall</b>.

<p align="center">
<br/>
<img src="https://i.imgur.com/HURwArk.png" height="100%" width="100%" alt="Navigate to the Firewall ruleset"/>
</p>

I then click on <b>+ Create firewall policy</b> to make the more restricted SSH and RDP firewall policy that I will call <b>limit-ports</b>. In the Firewall Rule Details form boxes, I provide a description and turn on logging so that going forward if anyone attempts to access our restored VM through an SSH or RDP connection, that we can audit how the Firewall allowed or denied them. We also specify that this rule only allows connections to VMs with the cc tag by typing cc into the <b>Target Tags</b> box. 

<p align="center">
<br/>
<img src="https://i.imgur.com/Ak1qAzM.png" height="60%" width="60%" alt="Create new firewall rule config page"/>
</p>

We then specify the allowed IP range that can connect to the cc-tagged VMs over SSH and RDP by typing <b>35.235.240.0/20</b> in the Source IPv4 ranges box and <b>22,3389</b> in the TCP Ports box and <b>Create</b>.

<p align="center">
<br/>
<img src="https://i.imgur.com/DHzazXo.png" height="60%" width="60%" alt="Specify the allowed range and ports"/>
</p>

Once the more restrictive SSH and RDP allow rule is created, I see it at the top of the VPC firewall rule set.

<p align="center">
<br/>
<img src="https://i.imgur.com/c41fjzO.png" height="100%" width="100%" alt="New rule in the top of the firewall ruleset"/>
</p>

I am now free to delete the other more permissive SSH and RDP rules, and I will also delete the ingress ICMP rule from all public IP ranges which allows for external reconnaissance of our VPC through ping requests. I click on the filter boxes next to these three rules and click <b>Delete</b>.

<p align="center">
<br/>
<img src="https://i.imgur.com/Z6pr0vn.png" height="100%" width="100%" alt="Firewall rules to delete are selected"/>
</p>

This triggers a Delete confirmation box where I click <b>Delete</b> again.

<p align="center">
<br/>
<img src="https://i.imgur.com/ZWX3v4T.png" height="100%" width="100%" alt="Delete confirm page"/>
</p>

Once deleted, I see only the remaining more restrictive rules.

<p align="center">
<br/>
<img src="https://i.imgur.com/BF6OO9V.png" height="100%" width="100%" alt="Resulting firewall ruleset"/>
</p>


<h2>Conclusion</h2>

This walk-through of an incident investigation, containment, eradication, recovery, and configuration hardening in a Google Cloud VPC of a major global company demonstrates how misconfigurations of cloud resources and infrastructure can make it extremely easy for attackers to steal sensitive data. Here, the immutability of our compute resources made isolation, tear-down, and restoration very quick. This also shows how compliance scanning, in this case, PCI DSS scanning, of cloud resources can help prevent attacks such as these, and that remediation for least privilege access and zero trust through the native Google Cloud user interface is a pretty streamlined process. 


<!--
 ```diff
- text in red
+ text in green
! text in orange
