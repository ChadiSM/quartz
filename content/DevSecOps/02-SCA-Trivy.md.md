---

---

------------------------
![[Pasted image 20261216150753.png]]
![[Pasted image 20261216150817.png]]

- ##### We now have a new file called  trivy-fs-high-crit.json with only the high and critical vulnerabilities. As well we can see in our terminal the output of our scan
![[Pasted image 20261216151017.png]]

- ##### Let's look closer at the critical ones
![[Pasted image 20261216151556.png]]
![[Pasted image 20261216151941.png]]

- ##### Seems like we only have critical vulnerabilities in our package-lock.json
- ##### At this point we need to know what is about CVE-2023-46233 is about, so let's take a look
![[Pasted image 20261216152047.png]]
- ##### Crypto-js
- ###### CVE-2023-46233

- ##### Now we are going to see how we can fix it and make a ticket for our developers to solve it. In the same text we can know how we can mitigate this vulnerability 
![[Pasted image 20261216152815.png]]
- ###### However if we scroll we can also take a look to this potential mitigation if for some reason we aren't able to update to version 4.2.0
![[Pasted image 20261216152940.png]]


- ##### Now we want to create our first SBOM 
![[Pasted image 20261216154339.png]]
![[Pasted image 20261216154552.png]]

- ##### Trivy got us 1103 dependencies and libraries from third party we use purl because in trivy it's like the id of each one
![[Pasted image 20261216161439.png]]

- ##### We can up  crypto.js and find  what depends on it and what crypto-js depends on
![[Pasted image 20261216161549.png]]
![[Pasted image 20261216161654.png]]

- ##### Our job as DevSecOps is to check if the vulnerability actually affects our project, so let's search for PBKDF2 
![[Pasted image 20261216165536.png]]
![[Pasted image 20261216165414.png]]

- ##### We now see clearly that it is only the package file and not in the source code

###### Resume Ticket: Transitive dependency (crypto-js@3.3.0, CVE-2023-46233, CRITICAL)
###### Impact: It's not reachable in app/ PBKDF2 is never used  in the source code
###### Remediation: We should update crypto-js >=4.2.0.


## Secure Gate

- ##### As we did before we create a file with set of rules the same commands we already used manually but now we are going to automate them
![[Pasted image 20261216162913.png]]

