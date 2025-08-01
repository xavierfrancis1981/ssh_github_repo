# Create ssh-key generation to connect your github

### You may need to go to your home directory using following: For Example

```
cd /Users/xavierfrancis
ls -la
```
### change the folder into .ssh and do the command and follow the instruction on the screen
```
cd .ssh
ssh-keygen -t rsa -b 4096 -C "your_email.com"
```
### This will create following files
id_rsa - This is the private Key
id_rsa.pub - This is the public key and this is the key you may need tp share in your github repo
### Now you need to copy your public key and paste that into you github. For that you need to use following command
```
cat id_rsa.pub
```
### copy the entire key and paste that into the github repository
### Go to you "profile picture > settings > SSH and GPG Keys"
### paste the public key into the little box and create it

### Now its time to check keypair is working or not. Please follow the instruction bellow
### used to start the ssh-agent in the background and set up your shell to use it
```
eval `ssh-agent -s`
```
### load a specific SSH private key into your local SSH agent, which manages authentication so you don’t have to enter your passphrase every time you use the key.
```
ssh-add id-rsa-keypair
```
### Attempts to connect to GitHub over SSH.
```
ssh -T git@github.com
```
"Hi xavierfrancis1981! You've successfully authenticated, but GitHub does not provide shell access."
## Now you are ready to push your file without any authentification

### Once you successfully connected, go to your github and create a new repository
### You can have a similar repo in your local system as well and from where we are going to push the files to teh git hub
```
git init
git status
git add .
git status
git commit -m "first commit"
git branch -M main
git remote add origin git@github.com:xavierfrancis1981/ssh_test_repo.git
git push -u origin main 
```
