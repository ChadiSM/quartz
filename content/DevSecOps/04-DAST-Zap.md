![[../../Pasted image 20261218153558.png]]
-------------

- ##### Let's start whit running our juice shop project locally with docker 
![[../../Pasted image 20261218122245.png]]
![[../../Pasted image 20261218125340.png]]
- ##### --rm: we want to delete the temporary container is ZAP creating for us
- ###### --network host: With this command we are able to connect ZAP with our project which is running on 127.0.0.1:3000
- ######  -v "$(pwd)/reports:/zap/wrk:rw": path where ZAP is going to drop the results of the scan
- ######  zap-baseline.py: official  ZAP script to run fast and passive scan
- ######  -t [http://127.0.0.1:3000](http://127.0.0.1:3000): Our target to scan
- ###### -r zap-baseline.html / -J zap-baseline.json: Our reports in format HTML and JSON.



- ##### At this point we should look at  our passive scan so we can in the following steps we can do a deeper scan
![[../../Pasted image 20261218125434.png]]

- ###### As we did before, we can **use** `jq` to have a clear view of what the scan is giving back to us.
![[../../Pasted image 20261218132510.png]]
![[../../Pasted image 20261218132527.png]]

- ###### I am going to take a closer look at that file at this point we have "header not set"
![[../../Pasted image 20261218134422.png]]

- ###### I'm not sure what I am facing, so I am going to do a little research about **the** Content Security Policy **(CSP)** header not set vulnerability.
![[../../Pasted image 20261218135841.png]]

- ###### If we want to simulate a real environment, we **shouldn't** modify the source code of the project without knowing what could go wrong or break, so we can create a reverse proxy with our rules **as a compensating control**.
![[../../Pasted image 20261218140239.png]]
- ###### Let's create our **proxy server**. We have a safe environment, so I am going to use port 8080 for the reverse proxy and forward traffic to port 3000. Also, we are going to configure our headers.
![[../../Pasted image 20261218140827.png]]
![[../../Pasted image 20261218154457.png]]

- ###### As we did before, we start our container with our **proxy server** in it.

![[../../Pasted image 20261218143008.png]]

- ######  Using curl we should make sure everything is working right
![[../../Pasted image 20261218155015.png]]

- ###### We **run** the scan once again to verify that we **fixed** it
![[../../Pasted image 20261218143308.png]]
![[../../Pasted image 20261218153559.png]]

- ###### The **compensating** control we made is only **temporary until** we can fix the issues with the developer team. As we can see in the picture, **CSP Header Not Set** (and **Cross-Domain Misconfiguration**) are **no longer** there, and the .bak files now return 403 Forbidden because all traffic is going through our reverse proxy where we put our rules.
