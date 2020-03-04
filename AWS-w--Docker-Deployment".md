# Project R2 

## Xiaomei Yu
## CS651
### Section 1:
Install Simple PhotoSite in Ruby on Rails use SQLite database ONTO an Amazon EC2 instance
Use Ubuntu 18.04 to deploy Project1's Ruby on Rails application in a development environment on an Amazon instance. Purpose: We can implement all the functions of project1 in the EC2 instance.
Yotube URL: https://www.youtube.com/watch?v=MexH1fnjPOI 

### Section 2: Demonstration of Application working
Choose EC2 on Amazon AWS console
![](https://github.com/TracyMeimei/PhotoSite/blob/master/images/1.1.png)
![](https://github.com/TracyMeimei/PhotoSite/blob/master/images/1.2.png)
launch an instance
![](https://github.com/TracyMeimei/PhotoSite/blob/master/images/1.3.png)
Ubuntu server 18.04 LTS(HVM)
![](https://github.com/TracyMeimei/PhotoSite/blob/master/images/1.4.png)
use port 3000 to access our Ruby on Rails
![](https://github.com/TracyMeimei/PhotoSite/blob/master/images/1.5.png)
create a new key pair, and download key pair
![](https://github.com/TracyMeimei/PhotoSite/blob/master/images/1.6.png)
connect to our EC2 instance by click connect 
![](https://github.com/TracyMeimei/PhotoSite/blob/master/images/1.7.png)

Add this ssh command host public DNS address
![](https://github.com/TracyMeimei/PhotoSite/blob/master/images/1.PNG)

install everything we need.
sudo apt-get update
sudo apt-get install ruby-full build-essential
sudo apt-get install rubygems
sudo gem install rails
sudo apt-get install libsqlite3-dev
sudo gem install sqlite3-ruby
sudo apt-get install nodejs npm
![](https://github.com/TracyMeimei/PhotoSite/blob/master/images/2.PNG)
![](https://github.com/TracyMeimei/PhotoSite/blob/master/images/3.PNG)
transfer the photosite.zip file from local machine to the Ubuntu machine, and check our PhotoSite file transfer successfully
![](https://github.com/TracyMeimei/PhotoSite/blob/master/images/4.PNG)
unzip the file, run bundler install command
![](https://github.com/TracyMeimei/PhotoSite/blob/master/images/5.PNG)
start rails server
![](https://github.com/TracyMeimei/PhotoSite/blob/master/images/6.PNG)
I failed here, cannot connect successfully

### Section 3: Discussion of anything NOT working
When I installed all the dependency gems, it told me Ruby Version is 2.5.1, but Gemfile specified 2.6.5. 

### Section 4:
Yotube URL: https://www.youtube.com/watch?v=MexH1fnjPOI 

### Section 5: Special ISSUE 1 "what happens when an instance stops running?"
When the instance stops, data on the instance is lost. To avoid this, we must create an AMI image and place it in an S3 bucket.
create an image, Snapshot and AMI created, and then go to the instance state and stop. Detach Volume and delete the old volume. Attach volume to the instance and restart instance.
![](https://github.com/TracyMeimei/PhotoSite/blob/master/images/2.1.png)

### Section 6: Special ISSUE 2 "what happens when you reboot an instance and what can you do?"
When we reboot the instance, another instance has already started and a new public domain ID address will be generated. To avoid this, associate an Elastic IP address with EC2 instance. Therefore, creating an Elastic IP for our EC2 instance can solve this problem.
Associate a new address in dashboard elastic IP. Then the elastic IP is associated with the instance

![](https://github.com/TracyMeimei/PhotoSite/blob/master/images/2.2.png)
![](https://github.com/TracyMeimei/PhotoSite/blob/master/images/2.3.png)











