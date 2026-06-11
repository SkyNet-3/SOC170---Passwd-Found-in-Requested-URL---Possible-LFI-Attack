<h1>SOC170 - Passwd Found in Requested URL - Possible LFI Attack</h1>


<h2>Description</h2>
This lab reviews a possible LFI attack alert triggered by SOC170. According to the security alert, an external IP has made a URL request that contains ../../../../etc/passwd. This is a typical directory traversal attack used by attackers to access the root directory where user accounts files are stored. Attackers attempting LFI attacks are trying to local files to see sensitive and valueable information for furthering their attacks. Let’s analyze the alert and take a closer look at the potential impact.
<br />


<h2> Utilities Used</h2>

- <b>LetsDefend SIEM</b>
- <b>LetsDefend Log Management</b> 
- <b>LetsDefend Email Security</b>
- <b>LetsDefend EDR</b>
- <b>VirusTotal</b>

<h2>Environments Used </h2>

- <b>Windows 10</b> (22H2)

<h2>Alert walk-through:</h2>

<p align="center">
Go to investigation channel in Monitoring to get the context of the alert: <br/>
<img src="https://i.imgur.com/kk6ZiIs.jpeg" height="70%" width="70%" alt="Disk Sanitization Steps"/>
<br />
<br />
After taking ownership of the case, the rule name was triggered by a combination of /get_user_info/ and these repeated request being made from an external user. This is  HTTPS POST inbound traffic being sent from an external IP into an Internal server. :  <br/>
<img src="https://i.imgur.com/CVMCejd.jpeg" height="50%" width="50%" alt="Disk Sanitization Steps"/><img src="https://i.imgur.com/zYjtZ4N.jpeg" height="50%" width="50%" alt="Disk Sanitization Steps"/>
<img src="https://i.imgur.com/QH2ekLe.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Shenzhen Tencent Computer Systems Company Limited is the owner. This is inbound traffic. Based off of VT details and relations this is likely a dynamically assigned IP by the cloud vps provider to the endpoint. IP address reputation is listed has a -19 community score. <br/>
<img src="https://i.imgur.com/vteJtIy.jpeg" height="50%" width="50%" alt="Disk Sanitization Steps"/>
<img src="https://i.imgur.com/MjR5085.jpeg" height="70%" width="70%" alt="Disk Sanitization Steps"/>
<br />
<br />
Time to examine the URL parameters for any embedded suspcious behavior in Log management:  <br/>
<img src="https://i.imgur.com/RjCFTPV.jpeg" height="60%" width="60%" alt="Disk Sanitization Steps"/>
<br />
<br />
When analyzing the raw logs in LM, the HTTPS GET request from the external IP included the LFI payload ../../../../etc/passwd to an internal web server. Traffic was permitted but server-side error response 500 occured with response size of 0, This would typically mean attack is seemingly unsuccessful.  <br/>
<img src="https://i.imgur.com/KGhaLdi.jpeg" height="50%" width="50%" alt="Disk Sanitization Steps"/>
<br />
<br />
The traffic was malicious because it contained the LFI payload:  <br/>
<img src="https://i.imgur.com/sCujGob.jpeg" height="60%" width="60%" alt="Disk Sanitization Steps"/>
<br />
<br />
This was LFI:  <br/>
<img src="https://i.imgur.com/u1dOxvU.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
This was not planned. After Email Security was checked by IP address and hostname to determine whether this alert was a planned pen test or a security simulation, no emails were found:  <br/>
<img src="https://i.imgur.com/TowIxaS.jpeg" height="50%" width="50%" alt="Disk Sanitization Steps"/>
<img src="https://i.imgur.com/LirR6Ra.jpeg" height="50%" width="50%" alt="Disk Sanitization Steps"/>
<br />
<br />
This was an inbound HTTP request. Internet to Company Network:  <br/>
<img src="https://i.imgur.com/h3wEizW.jpeg" height="60%" width="60%" alt="Disk Sanitization Steps"/>
<br />
<br />
check if the attack was successful:  <br/>
<img src="https://i.imgur.com/toHZfZt.jpeg" height="60%" width="60%" alt="Disk Sanitization Steps"/>
<br />
<br />
Although the malicous GET request was permitted, The raw logs showed a server side error 500, 0 response size, the EDR proccesses and network actions show there weren't any post delivery exploitations. this attack was unsuccessful. : <br/>
<img src="https://i.imgur.com/KGhaLdi.jpeg" height="60%" width="60%" alt="Disk Sanitization Steps"/><img src="https://i.imgur.com/kyrYYEm.jpeg" height="60%" width="60%" alt="Disk Sanitization Steps"/><img src="https://i.imgur.com/etGhLuL.jpeg" height="60%" width="60%" alt="Disk Sanitization Steps"/>
<br />
<br />
Attack was unsuccessful. :  <br/>
<img src="https://i.imgur.com/ClHmwIZ.jpeg" height="60%" width="60%" alt="Disk Sanitization Steps"/>
<br />
<br />
Add the artifacts that were examined in the investigation :  <br/>
<img src="https://i.imgur.com/DQqNJgo.jpeg" height="60%" width="60%" alt="Disk Sanitization Steps"/>
<br />
<br />
This was an unsuccesful attack, so escalation is not needed :  <br/>
<img src="https://i.imgur.com/wjPCpa8.jpeg" height="60%" width="60%" alt="Disk Sanitization Steps"/>
<br />
<br />
write your analyst notes and close the case :  <br/>
<img src="https://i.imgur.com/iKOj7ri.jpeg" height="60%" width="60%" alt="Disk Sanitization Steps"/>
<br />
<br />
Lastly, the alert triggered was a True Positive because the security system correctly identified the LFI payload in the URL request :  <br/>
<img src="https://i.imgur.com/Ls0wn7E.jpeg" height="60%" width="60%" alt="Disk Sanitization Steps"/>
<br />
<br />
</p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
