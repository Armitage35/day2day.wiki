# Deploying Day2Day
This piece of documentation aims at deploying the app easily on Digital cloud
Doc done with the help of this [video](https://youtu.be/_GSOnHRYSS0)

## Set up
### Digital Ocean
From what I could see, Digital Ocean is simpler to sign in using SSL without an app running on it (which is not the case with CloudFoundry for exemple). Create a server using ubuntu

### Putty
Simply because I was not able to use SSH login I had to go trough the use of Putty to log in to my machine. You will need both Putty AND Putty gen (the latter will create the SSH keys for you) to deploy on a new server.

## Deploying
1. Create SSH keys with Putty Gen
1. Open Putty and log in to your machine using its IP, "root" as a user name and tell Putty to use your keys by going to Connection > SSH > Auth and give it the private key putty gen generated
1. Save the config and run
1. Agree to the error message that will pop up. You're now in the server
1. You now need to install nodejs. To do so use `curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -` to install node and `sudo apt-get install -y nodejs` to install the latest stable version
1. 