<h1>Incident Response to a (fictitious) Data Breach in Google Cloud</h1>


<h2>Description</h2>
This walk-through demonstrates how to run incident response to a data breach at a major global company, how to contain the threat, prevent further breaches through the same vulnerable pathways, and how recover compromised, malware-infected virtual machines (VMs, in this case virtual servers) on Google Cloud Platform (GCP). I completed this simulation on GCP as my capstone project in the Google Cloud Cybersecurity certificate training program created by Google Cloud and taught by Google Cloud Security staff. In this walk-through, I use Google Cloud Security Command Center to conduct a PCI DSS compliance scan of my Virtual Private Cloud (VPC) virtual machine instances, storage buckets, and virtual private network (VPN) firewall rules to examine configuration violations findings that led to the breach. I then stop and tear down a virtual machine that was infected with malware during the breach and restore it from a last-known-clean VM snapshot (a backup of the same virtual server). I remediate various critical and high risk vulnerabilities on the restored VM, close off public access to a storage bucket exposed to the public internet, and set uniform policies on the bucket. Finally, I restrict access to the VPC by creating more narrow firewall SSH and RDP allow-rules that are auditable through enabled logging. While this is a simulated scenario, the project takes place in a live VPC on GCP, and all activities make use of real GCP security, configuration, and architectural deployment tools in the Google Cloud Console and Security Command Center. 

<h2>Scenario</h2>
I am a junior cloud security analyst at Cymbal Retail (CR), a fictitious market powerhouse with 170 physical stores and an online platform across 28 countries. CR reported $15 billion in revenue the prior year, and employs 80,400 employees across the world. One morning, the security team detects unusual activity within their systems. Further investigation into this activity quickly reveals that the company has suffered a massive security breach across its applications, networks, systems, and data repositories. Attackers gained unauthorized access to sensitive customer information, including credit card data, and personal details. This incident requires immediate attention and thorough investigation. 

<h2>Incident Response Activities</h2>

<h3>Step 1: Gather and Analyze the Available Information</h3>

The first thing I do is login to the company's Google Cloud Console for the VPC.

<p align="center">
<br/>
<img src="https://i.imgur.com/M1aABKq.png" height="100%" width="100%" alt="Google Cloud Console image"/>
</p>


<h4>1a. Check the VPC Risk Misconfigurations List</h4>

I then navigate to the Security Command Center to look at the Risk exposure of this VPC in Risk -> Misconfigurations and see that there are High risk misconfiguration findings in the Firewall, a compute instance (a virtual machine/server), and a storage bucket. 

<p align="center">
<br/>
<img src="https://i.imgur.com/8z9ItAF.png" height="100%" width="100%" alt="Misconfigurations table"/>
</p>

While there are also medium- and low-level findings, I want to hone in on the high-level findings first since that is likely the source of the unauthorized incursion into our VPC. 

<h4>1b. Run a PCI DSS Compliance Scan</h4>

Also, since this compromise accessed systems that included credit card information of our customers, I am going to run a PCI DSS compliance scan and see where the VPC is out of compliance. PCI DSS stands for Payment Card Industry Data Security Standard and sets out various requirements for our company to securely handle customer payment-card information.

To do this in the Google Cloud Security Command Center, I click on the Security menu, then Compliance, and then in the PCI DSS 3.2.1 tile, I click View details.

<p align="center">
<br/>
<img src="https://i.imgur.com/gk6J3dA.png" height="100%" width="100%" alt="PCI DSS compliance scan graph"/>
</p>

<p align="center">
<br/>
<img src="https://i.imgur.com/yREcEko.png" height="100%" width="100%" alt="PCI DSS findings list"/>
</p>

I filter the findings by clicking on the Findings column so all non-compliant findings filter to the top.

I then expand each of the non-compliant findings so I can see more detail.

<p align="center">
<br/>
<img src="https://i.imgur.com/yXolXpY.png" height="100%" width="100%" alt="PCI DSS findings expanded"/>
</p>

<p align="center">
<br/>
<img src="https://i.imgur.com/kXaOK1t.png" height="100%" width="100%" alt="PCI DSS findings expanded 2"/>
</p>

Here I see that there are some logging issues we need to deal with, that there are some firewall rules that are allowing all IP addresses, including from the public internet, to use Remote Desktop Protocol (RDP) and Secure Shell (SSH) (ports 3389 and 22) to access our VPC, there are some roles that haven't been properly restricted to least privileges, and there isn't an appropriate firewall rule generally denying all traffic that hasn't been explicitly allowed to leave our network (a catch-all egress deny rule). From this, I'm already thinking that the RDP and SSH exposure, which allows users to take control of a machine from a remote location is the likely culprit for how the attackers got in. They probably brute forced one of those (tried millions of passwords with a password hacking tool to log in) and I need to close off all access to those ports for anyone who is not in our admin and security teams.


<h4>1c. Get Detail on the High Risk Misconfiguration Details</h4>

Now that I have a sense of what is listed in the PCI DSS report, I will turn back to get more detail on the three high-level misconfiguration issues in the VPC: the storage bucket, the compute instance (VM), and the firewall. 

<h5>Storage Bucket</h5>

First, I'll take a look at the storage bucket issues. In the Security Command Center, I go to Findings, and in the Quick filters panel, in the Resource Type section, I check the box Google Cloud storage bucket. There I see three entries - Public bucket ACL which means our storage bucket with our internal data is open for anyone on the internet to access (Yikes!!); Bucket policy only disabled (no one has set a policy to restrict access to this bucket); and Bucket logging disabled, so we have no way of tracking any activities on this bucket. This could have been our oversight in setting up this storage bucket or the attacker may have disabled logging so that their activities were not documented as they stole our internal data.

<p align="center">
<br/>
<img src="https://i.imgur.com/sAUdwjf.png" height="100%" width="100%" alt="Storage Bucket misconfigurations list"/>
</p>

<h5>Bucket Remediation Plan</h5>

One thing is for sure, I need to remove public access to our internal data by disabling public bucket access, and I need to set a uniform bucket level access policy to enforce that rule for all objects in the bucket so this type of data breach can't happen again.

<h5>Compute Instance (VM)</h5>

Next, I will look at the details about the Misconfigured Compute Instance. In the same console, I just unclick the Google Cloud storage bucket check in the Resource Type section of the Quick filters panel, and now check the box next to Google compute instance. 

<p align="center">
<br/>
<img src="https://i.imgur.com/6TLGaWL.png" height="100%" width="100%" alt="Compute Instance misconfigurations list"/>
</p>

In the Resource display name, I see that the problematic VM is cc-app-01, and it looks like it reached out to a bad web domain hosting malware and got infected. It also doesn't have secure boot enabled so if it is booted up, the system doesn't check if the code that it is booting is authorized, so malware can load at boot-time, compromising the VM. It's also using a default service account that has a wide range of access rather than a more restricted scope of privileges. The VM is using a public IP address, allowing external actors to directly access it, and it has full access to all Google Cloud APIs.

<h5>VM Remediation Plan</h5>

I need to tear this malware-ridden VM down, restore it from a recent clean snapshot (backup) from before it was infected, set up secure boot, remove its public IP address, and modify its configurations to restrict its permissions and access to it. 

<h5>Firewall</h5>

Lastly, I'll look at the details of the Firewall misconfigurations that Security Command Center found. I go back to the Findings page, uncheck Google compute instance and this time, check the box next to Google compute firewall. I also will take a look at findings from the last 30 days with this one, by changing the Time Range field.

<p align="center">
<br/>
<img src="https://i.imgur.com/HbZprra.png" height="100%" width="100%" alt="Firewall misconfigurations"/>
</p>

Here I see again what I saw in the PCI DSS report - SSH and RDP are open to any IP address in our VPC over the internet, and I also see that firewall rule logging is disabled, so there's no record of which firewall rules have been applied and what traffic has been allowed or denied into our VPC. 

<h5>Firewall Remediation Plan</h5>

I need to restrict SSH and RDP access so no unauthorized actors from the internet can use these protocols to break into our VPC and take control of our VMs. I also need to enable logging to see what external IPs are trying to break in. 

<h3>Step 2: Contain, Restore, Eradicate</h3>

<h4>Contain</h4>

Now that I know where the malware is, I can contain it by stopping the infected VM from running. In the Google Cloud Console, in the Navigation menu, I select Compute Engine, and then VM instances where I can view a list of the VMs in my VPC. There I see the infected cc-app-01.

<p align="center">
<br/>
<img src="https://i.imgur.com/f2qbT73.png" height="100%" width="100%" alt="VM instances list"/>
</p>

I check-mark the filter box next to the cc-app-01 and click on the Stop button.

<p align="center">
<br/>
<img src="https://i.imgur.com/Utr5qkM.png" height="100%" width="100%" alt="Stopping the infected VM"/>
</p>

In the Stop warning box, I then click Stop again

<p align="center">
<br/>
<img src="https://i.imgur.com/m2G7aRQ.png" height="100%" width="100%" alt="Stop warning box"/>
</p>

After a few minutes, Google Cloud Console notifies me that the VM instance has been stopped.

<p align="center">
<br/>
<img src="https://i.imgur.com/KeHycFZ.png" height="100%" width="100%" alt="VM list with infected instance stopped"/>
</p>

<h4>Restore</h4>

Since the malware is only affecting that one VM, it is now safe to spin up a clean version of the cc-app-01 VM from a recent backup, a snapshot.

To do this, I click on the button + Create instance

<p align="center">
<br/>
<img src="https://i.imgur.com/4ptOAph.png" height="100%" width="100%" alt="Create instance button"/>
</p>

I then give the clean recovery VM the name cc-app-02 to distinguish it from the infected VM that is stopped in my VM instances list.

<p align="center">
<br/>
<img src="https://i.imgur.com/NqLP8fm.png" height="100%" width="100%" alt="Give unique name to recovered instance"/>
</p>

Under Machine type, I select a Shared-core, e2-medium

<p align="center">
<br/>
<img src="https://i.imgur.com/eVmRzIr.png" height="100%" width="100%" alt="VM type"/>
</p>

Rather than spinning up this new VM with a new and empty Linux Debian image, now I identify the snapshot to recover to this VM by clicking on OS and Storage and then Change. I select the Snapshots tab and then in the Snapshot drop-down menu, I select cc-app01-snapshot, and then click Select.

<p align="center">
<br/>
<img src="https://i.imgur.com/56fbo40.png" height="100%" width="100%" alt="Choosing a VM snapshot to restore"/>
</p>

I see that cc-app01-snapshot is now designated on what was the Image line, but which is now the Snapshot line (below).

<p align="center">
<br/>
<img src="https://i.imgur.com/IXFXqAn.png" height="100%" width="100%" alt="Snapshot is now listed in image place"/>
</p>

In the Networking section, I now assign the cc tag to this VM so that later when changing those overly permissive SSH and RDP firewall rules, I can make an allow rule that restricts SSH and RDP access to this target VM only by certain administrators. 

<p align="center">
<br/>
<img src="https://i.imgur.com/axp8W0m.png" height="100%" width="100%" alt="Assigning the cc tag to the VM"/>
</p>

I will now make sure that this restored VM is not assigned a public IP address that anyone from the internet can send packets to, so I expand the External IPv4 address drop-down menu and select None.

<p align="center">
<br/>
<img src="https://i.imgur.com/hCyji03.png" height="100%" width="100%" alt="Removing public IP address"/>
</p>

To assign it a more restricted service account, I change the account from default to a more tailored user service account, in this simulation, the Qwiklabs User Service Account. 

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

And then I click on the cc-app-02 link in the VM instances list

<p align="center">
<br/>
<img src="https://i.imgur.com/Ikk1vX7.png" height="100%" width="100%" alt="Click on the cc-app-02 link"/>
</p>

That takes me to the cc-app-02 instance page, where I click Edit

<p align="center">
<br/>
<img src="https://i.imgur.com/Y1qocN8.png" height="100%" width="100%" alt="Click edit on the VM page"/>
</p>

And then I scroll down to the Security and Access section where I see Turn on Secure Boot is unchecked

<p align="center">
<br/>
<img src="https://i.imgur.com/lzYcd9V.png" height="100%" width="100%" alt="Unchecked Turn on Secure Boot"/>
</p>

I check the box next to Turn on Secure Boot and click Save

<p align="center">
<br/>
<img src="https://i.imgur.com/nNQAnLw.png" height="100%" width="100%" alt="Check the Turn on Secure Boot box"/>
</p>

With Secure Boot enabled, I restart the restored cc-app-02 VM by checking the box next to cc-app-02 and clicking Start/Resume

<p align="center">
<br/>
<img src="https://i.imgur.com/yZt6kMH.png" height="100%" width="100%" alt="Restart the restored VM"/>
</p>


<h4>Eradicate</h4>

Once the clean, restored instance is up, running, and validated following a secure boot process, it is safe to delete the infected instance, cc-app-01. I uncheck the box next to cc-app-02, check the box next to cc-app-01, click on the three (more) dots in the Connect column on the cc-app-01 line, and click Delete.

<p align="center">
<br/>
<img src="https://i.imgur.com/oFRSz2H.png" height="100%" width="100%" alt="Click on the three dots to delete"/>
</p>

I can see now that the infected app has been deleted from my VM instances list.

<p align="center">
<br/>
<img src="https://i.imgur.com/rE5pH7Y.png" height="100%" width="100%" alt="Infected app has been deleted"/>
</p>

<h3>Step 3: Harden the Exposed Cloud Storage Bucket</h3>

I can now make sure that Cymbal Retail's internal data can't be accessed from the public internet by turning on the public access prevention feature on our exposed storage bucket and by setting a uniform bucket-level access control policy. 

First thing that I do is navigate to the storage buckets page by using the Google Cloud Console's navigation menu, clicking on Cloud Storage, and then Buckets. This will show me a list of the buckets in Cymbal Retail's Google Cloud VPC. 

<p align="center">
<br/>
<img src="https://i.imgur.com/YoIrSuW.png" height="100%" width="100%" alt="Storage buckets list"/>
</p>

I click on the misconfigured bucket name link which opens the bucket's page

<p align="center">
<br/>
<img src="https://i.imgur.com/wvvcY8q.png" height="100%" width="100%" alt="Click on bucket name link"/>
</p>

Inside of this publicly accessible bucket is a CSV file named myfile.csv - this is an artifact of the attack and contains the sensitive information that was dumped by the malicious attacker. 

To close off access to this bucket so that members of the public internet cannot access its contents, I click on the Permissions tab and then in the Public Access tile, I click on Prevent public access.

<p align="center">
<br/>
<img src="https://i.imgur.com/o7b9xwJ.png" height="100%" width="100%" alt="Click on Prevent public access"/>
</p>

This opens a confirm box where I then click Confirm

<p align="center">
<br/>
<img src="https://i.imgur.com/6oX9klI.png" height="100%" width="100%" alt="Click on Confirm in the confirm box"/>
</p>

Next, I change the manner in which the access policy is applied to the bucket. It is currently set to Fine Grained which is for setting individual policies for individual objects in the bucket. I want to change it to Uniform so that the restricted access policy applies at the bucket-level to the bucket as a whole and to all objects inside it. 

<p align="center">
<br/>
<img src="https://i.imgur.com/rS5cfpA.png" height="100%" width="100%" alt="Click on Uniform radio button"/>
</p>

I also want to restrict which authenticated users have access to the bucket and its contents. Currently, allUsers are listed as principals of the bucket but really, only certain groups in Cymbal Retail should have access to this bucket. 

To do that, I find the allUsers line in the Bucket details Permissions list, check the box next to the allUsers principal and the edit pencil on that line next to the Inheritance column.

<p align="center">
<br/>
<img src="https://i.imgur.com/JgEV2kT.png" height="100%" width="100%" alt="Click on allUsers in the bucket Permissions list"/>
</p>

In the edit page that opens, to the right of the Storage Legacy Bucket Reader role, I click the trash can icon to delete the role and then I click Save.

<p align="center">
<br/>
<img src="https://i.imgur.com/MpBCVkt.png" height="100%" width="100%" alt="Delete allUsers role"/>
</p>

I then check to see that the allUsers Principal has been removed from the bucket Permissions list while others who should have access to the bucket are still on the list.

<p align="center">
<br/>
<img src="https://i.imgur.com/GrPmjFP.png" height="100%" width="100%" alt="allUsers has been removed from Permissions"/>
</p>

<h3>Step 4. Harden the Firewall</h3>

I can now finish the hardening remediation plan by limiting port access for RDP and SSH only to our Google Cloud Identity-Aware Proxy address range which is 35.235.240.0/20. This rule will also restrict RDP and SSH access to only machines in the "cc" tag group (which includes our restored VM cc-app-02). 

To get to the misconfigured VPC Firewall rules, I go to the Google Cloud Console's Navigation menu, then I click on VPC network, and then Firewall.

<p align="center">
<br/>
<img src="https://i.imgur.com/HURwArk.png" height="100%" width="100%" alt="Navigate to the Firewall ruleset"/>
</p>

I then click on + Create firewall policy to make the more restricted SSH and RDP firewall policy that I will call limit-ports. In the Firewall Rule Details form boxes, I provide a description and turn on logging so that going forward if anyone attempts to access our restored VM through an SSH or RDP connection, that we can audit how the Firewall allowed or denied them. We also specify that this rule only allows connections to VMs with the cc tag by typing cc into the Target Tags box. 

<p align="center">
<br/>
<img src="https://i.imgur.com/Ak1qAzM.png" height="100%" width="100%" alt="Create new firewall rule config page"/>
</p>

We then specify the allowed IP range that can connect to the cc-tagged VMs over SSH and RDP by typing 35.235.240.0/20 in the Source IPv4 ranges box and 22,3389 in the TCP Ports box and Create.

<p align="center">
<br/>
<img src="https://i.imgur.com/DHzazXo.png" height="100%" width="100%" alt="Specify the allowed range and ports"/>
</p>

Once the more restrictive SSH and RDP allow rule is created, I see it at the top of the VPC firewall rule set.

<p align="center">
<br/>
<img src="https://i.imgur.com/c41fjzO.png" height="100%" width="100%" alt="New rule in the top of the firewall ruleset"/>
</p>

I am now free to delete the other more permissive SSH and RDP rules, and I will also delete the ingress ICMP rule from all public IP ranges which allows for external reconnaissance of our VPC through ping requests. I click on the filter boxes next to these three rules and click Delete.

<p align="center">
<br/>
<img src="https://i.imgur.com/Z6pr0vn.png" height="100%" width="100%" alt="Firewall rules to delete are selected"/>
</p>

This triggers a Delete confirmation box where I click Delete again.

<p align="center">
<br/>
<img src="https://i.imgur.com/ZWX3v4T.png" height="100%" width="100%" alt="Delete confirm page"/>
</p>

Once deleted, I see only the remaining more restrictive rules

<p align="center">
<br/>
<img src="https://i.imgur.com/BF6OO9V.png" height="100%" width="100%" alt="Resulting firewall ruleset"/>
</p>


<h2>Conclusion</h2>

This walk-through of an incident investigation, containment, eradication, recovery, and configuration hardening in a Google Cloud VPC of a major global company demonstrates how misconfigurations of cloud resources and infrastructure can make it extremely easy for attackers to steal sensitive data. Here, the immutability of our compute resources made isolation, tear-down, and restoration very quick. This also shows how compliance scanning, in this case, PCI DSS scanning, of cloud resources can help prevent attacks such as these, and that remediation for least privilege access and zero trust through the native Google Cloud user interface is a pretty streamlined process. 


#BREAK OUT BOXES
<pre><b></b></pre>


<!--
 ```diff
- text in red
+ text in green
! text in orange
