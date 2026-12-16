
------------------

## 1. Initial Scan & Noise Reduction
- ##### We are going to start auditing our Juice Shop project using Gitleaks.
- ##### As a first step, we need to see how many leaks we are dealing with, so let's run our command:

![[Pasted image 20261215171207.png]]
![[Pasted image 20261215131554.png]]

- ##### Gitleaks found 1,001 leaks across 290 commits. That is a lot of noise, so we need to triage between false positives and true positives.

![[Pasted image 20261215133555.png]]

- ##### We need to identify which files these keys belong to by replacing `RuleID` with `File` in our script:
![[Pasted image 20261215134609.png]]

- ##### Now we have a clearer view of what we are dealing with, so we need to separate what is important from what is just noise.
- #### Worth looking into:
![[Pasted image 20261215134846.png]]

- #### Noise:
![[Pasted image 20261215135742.png]]

- ##### In the next step, we are going to create a `.gitleaks.toml` file to define custom rules and make the Gitleaks scan more accurate:

![[Pasted image 20261215140253.png]]
![[Pasted image 20261215140327.png]]
![[Pasted image 20261215140607.png]]

## 2. Triage, Remediation & Verification

- ##### We should take a closer look at the `terraform/networking.tf` file. For this task, we are going to inspect the JSON report first:
![[Pasted image 20261215144250.png]]

- ##### There is no reason to store an RSA private key in files where anyone with access to our GitHub repository could copy and use it, so we are going to remediate it.
- ###### I will start by reading the source code in `terraform/networking.tf` using `sed` around line 171 (where Gitleaks flagged the leak) to confirm it is a real vulnerability:
![[Pasted image 20261215145817.png]]

- ##### Once the vulnerability is confirmed, we can also use `sed` to harden our project with the following command:
- ###### sed -i (-i: can switch what we want) ´s{'s for search}|private_key.*|private_key = var.tls_private_key|' /app/infrastructure/terrafrom/networking.tf

![[Pasted image 20261215145903.png]]

- ##### Last but not least, we need to rescan the file to verify that our remediation worked. Here, I will use `dir` instead of `git` to scan the current working file on disk rather than the old Git commit history:
![[Pasted image 20261215150550.png]]

## 3. Custom Detection Rules (rules)
##### We detect in the first scan other vulnerabilities like this one 
![[Pasted image 20261215162446.png]]

##### So now we have to see better closer 
![[Pasted image 20261215162604.png]]

##### Seems like a base64 instead of a typicall password
- ##### Like we did before we are going to use sed to look better in the source code where gitleaks  point  us 
![[Pasted image 20261215163317.png]]

- ##### If we want to sanitize our plaintext passwords we can do it like before with sed but first we want to see how many password are exposed
 ![[Pasted image 20261215165817.png]]
![[Pasted image 20261215170000.png]]

- ##### We always want to ensure what we are doing so rescan the files is a good practice we can do
![[Pasted image 20261215170151.png]]

- ##### To keep learning we are going to work with ``--baseline-path`` . This is the way we are going to have a baseline for our project so its only going to alert us if anything new is trying to compromise our project. 
![[Pasted image 20261216125318.png]]

- ##### Once we have the baseline we can simulate a developer trying to push a secret key  into our repository and rescan to see if we can catch the leak
![[Pasted image 20261216132108.png]]

## Secure Gateway

- ##### Now I will create the file ``workflows`` where we are going to be able to  start automating processes
![[Pasted image 20261216142142.png]]

- ##### We are going to use name to name our rule
- ###### On: if for what branches are we going to protect 
- ###### In the next step we find permissions and always we want to make sure least privileges its set so only for read content
- ###### On the other hand in jobs section we set the virtual machine where we are going to prove that no leaks are pushed it this case we have ubuntu-latest
- ###### Last but not least we are goint to set the following steps and what configuration we are goint to use besides to use the secret token of github because is temporally and a good practice

