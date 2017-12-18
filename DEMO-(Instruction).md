**In the following instruction, we use local and AWS to inform where the command needs to run.**
```
local$  (on your local machine)
AWS$ (on your master AWS machine)
```

**1. Connect to the server**

Example: 
```sh
local$ ssh -i "MGLM.pem" ubuntu@ec2-XXX-XXX-XXX-XXX.us-east-2.compute.amazonaws.com
```
**2. Install python, python packages, aws commandline tools.**
```
sudo apt-get update && sudo apt-get -y upgrade
sudo apt-get install python
sudo apt-get install python-pip
sudo pip install paramiko
sudo apt install awscli
```
**3. Configure AWS Client [[link](http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html)]**

```sh
AWS$ aws configure

AWS Access Key ID [None]: XXXXXXXXXXXXXXXXXXXXX (Check yours)
AWS Secret Access Key [None]: XXXXXXXXYYYYYYYYYYYYY (Check yours)
Default region name [None]: us-east-2 (Check yours)
Default output format [None]: json
```
**4. Check configuration **
```sh
AWS$ aws ec2 describe-account-attributes
```

**5. Clone the repository**
```sh
git clone https://github.com/MLman/MMGLMAWS
```

**6. Prepare data**
Copy your data at /home/ubuntu/data/test
Rename the directory as it in the option file. 


**7. Copy Credential**
```
AWS$ mkdir ~/SECURITY_FILE/
local$ scp -i MGLM.pem MGLM.pem ubuntu@ec2-XXX-XXX-XXX-XXX.us-east-2.compute.amazonaws.com:/home/ubuntu/SECURITY_FILE/
(MGLM.pem should have the permission 400)
```

**8. Change the keypair file name in the ``AWS$ ~/MMGLMAWS/option.sh''.**
```sh
key_pair_file=MGLM.pem 
input_dir=~/data/test
security_group_ids="launch-wizard-2" # Check yours
image_id=ami-82f4dae7 # This keep changing. Check on AWS website. Ubuntu Server 16.04 LTS 
```
**9. Run the experiments**
```
AWS$ cd ~/MMGLMAWS
AWS$ ./main.sh
```