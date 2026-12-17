
--------
- ##### Today we start with SAST and we are going to use Semgrep as a tool to scan our project
![[../../Pasted image 20261217124438.png]]
![[../../Pasted image 20261217124715.png]]

- ###### semgrep scan: Start the scan 
- ###### --config auto: We say to semgrep to select auto configuration scan 
- ###### --json: Format to json
- ###### --output /path: We choose where we will save our output
- ###### --exclude: We want to exclude files like node_modules because they are too big and it's job for trivy and his function to scan libraries and dependencies 

- ##### At the first scan semgrep give back us a amount of data that we need to filtrate for what we are interested for so let's begin 
![[../../Pasted image 20261217130452.png]]

- ##### I want to check out run-shell-injection and -express-sequelize-injection
![[../../Pasted image 20261217130638.png]]
- ##### If we go back to our scan semgrep-app.json  and filtering for "run-shell-injection" we can take a look to the message semgrep is given us to know why is vulnerable and how to fix it as well semgrep show us the path we need 
![[../../Pasted image 20261217132650.png]]

- ##### Now we know where the vulnerability is let's take a closer see to the file
![[../../Pasted image 20261217132122.png]]

- ##### At this point we know:
   - ###### Path: .github/workflows/update-challenges-ebook.yml (Line 23,26)
   - ###### Error: the use of ${{ github.ref_name }} instead of use and intermediate environment variable with env
   - ###### Mitigation: Double quotes the environment variable like this "$ENVVAR"

- ###### As we know how can fix it let's go to make it and rescan update-challenges-ebook.yml
![[../../Pasted image 20261217141033.png]]

- ##### Now we can scan the file and see if it's work
![[../../Pasted image 20261217140722.png]]

-----------------------

- ###### Now we are going to move to the express-sequelize-injection and try to figure  out how to fix it
![[../../Pasted image 20261217141400.png]]

- ###### Let's get more information about what is happening in our code . 
![[../../Pasted image 20261217141534.png]]
![[../../Pasted image 20261217142914.png]]


- ###### CWE-89 SQL Injection
- ###### Adversaries could execute system commands, read edit or delete our records from the database
- ###### Mitigation input validation 

- ######  We can apply our input validation  this way and rescan our file making sure we did well
![[../../Pasted image 20261217145001.png]]
![[../../Pasted image 20261217145026.png]]

