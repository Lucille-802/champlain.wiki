# Deliverable 1


Each profile is for a specific type of traffic allowed through the firewall. For example, the Domain profile mainly covers the system services and processes.

# Deliverable 2


![D2](https://github.com/Lucille-802/champlain/blob/main/d2-block-rhidam.png)

# Deliverable 3


![D3](https://github.com/Lucille-802/champlain/blob/main/d3-connecting-to-girja.png)

# Deliverable 4


![D4](https://github.com/Lucille-802/champlain/blob/main/d4-ping-girja.png)

# Deliverable 5

### Neighbor1

### Access the website

15:44:50 192.168.2.119 GET /web1.html - 80 - 192.168.2.132 Mozilla/5.0+(Windows+NT+10.0;+Win64;+x64)+AppleWebKit/537.36+(KHTML,+like+Gecko)+Chrome/144.0.0.0+Safari/537.36+Edg/144.0.0.0 - 304 0 0 97

15:44:50 192.168.2.119 GET /favicon.ico - 80 - 192.168.2.132 Mozilla/5.0+(Windows+NT+10.0;+Win64;+x64)+AppleWebKit/537.36+(KHTML,+like+Gecko)+Chrome/144.0.0.0+Safari/537.36+Edg/144.0.0.0 http://192.168.2.119/web1.html 404 0 2 87


### Three failed login attempts


audit failure 7:47:52

audit failure 7:47:58

audit failure 7:48:05


### Successful login 

audit success 7:48:22


### RDP in accessing a website from the inside

15:48:38 192.168.2.119 GET /web1.html - 80 - 192.168.2.119 Mozilla/5.0+(Windows+NT+10.0;+Win64;+x64)+AppleWebKit/537.36+(KHTML,+like+Gecko)+Chrome/144.0.0.0+Safari/537.36+Edg/144.0.0.0 - 200 0 0 50

15:48:38 192.168.2.119 GET /favicon.ico - 80 - 192.168.2.119 Mozilla/5.0+(Windows+NT+10.0;+Win64;+x64)+AppleWebKit/537.36+(KHTML,+like+Gecko)+Chrome/144.0.0.0+Safari/537.36+Edg/144.0.0.0 http://192.168.2.119/web1.html 404 0 2 6


### Neighbor2

### Failing to access the website after port block

15:50:14 192.168.2.119 GET /favicon.ico - 80 - 192.168.2.156 Mozilla/5.0+(Windows+NT+10.0;+Win64;+x64)+AppleWebKit/537.36+(KHTML,+like+Gecko)+Chrome/144.0.0.0+Safari/537.36+Edg/144.0.0.0 http://192.168.2.119/web1.html 404 0 2 42

15:52:01 192.168.2.119 GET /favicon.ico - 80 - 192.168.2.156 Mozilla/5.0+(Windows+NT+10.0;+Win64;+x64)+AppleWebKit/537.36+(KHTML,+like+Gecko)+Chrome/144.0.0.0+Safari/537.36+Edg/144.0.0.0 http://192.168.2.119/web1.html 404 0 2 43

### RDP port blocked connection

No failed connection errors showed up in Event Viewer.

# Deliverable 6

IIS shows connections and logs connected to the website.

Event Viewer shows login successes and failures on the operating system.

Neighbor2's webttraffic is blocked, and only a 404 page is provided to them.

If 50 failed login attempts happened, then I would presume a brute force attack had been started on the operating system.

I would investigate failed login attempts if there were 8 or more within 5 minutes.