# Yum-Configuration-in-CentOS-Powerful-Package-Management-but-Requires-Precision-2025

<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/375346f8-9c4b-482f-873f-c5bf26055c0e" />

Yum Configuration is a term that is used for configuring the yum. [In easy language](https://rootlearning.in/), To install anything in our Centos Linux system we have to use yum and for that we have to install the yum.  Yum is the main software to install any other software and in the minimal installation yum has to be configured separately. In this post,We will learn how to configure yum locally in your Centos system.

How to do Yum Configuration?
For doing Yum Configuration, We have to setup the repos of yum in repo list. It is not that difficult as it sounds. Lets begin the process now.

Before we will start, I will let you know that Yum Configuration is needed only in minimal versions of CentOS. In graphical versions, Yum always create repo list on its own.

You will get the below error whenever you will try to install anything on a system where yum is not configured. The same error can occur due to no DNS entry in resolve file.

<img width="1006" height="568" alt="image" src="https://github.com/user-attachments/assets/64ffd4a0-c6fe-4489-b873-6d569ac1926d" />

<img width="940" height="701" alt="image" src="https://github.com/user-attachments/assets/349933b7-1258-4515-82ec-3b8ca034ccd2" />

Simple error would be “Cannot find a valid baseurl for repo: base/7/x86_64”.

Let’s start the process. First, We will check the repos of yum in [our system by the command](https://rootlearning.in/) “yum repolist”.

<img width="768" height="422" alt="image" src="https://github.com/user-attachments/assets/763e3b49-2496-43c0-b46b-663729a01a29" />

As we can see in the screenshot above that at the last repolist is showing 0 that means there is no yum repo available to install any software in the system. Now, To create the yum repolist we have to go to the repos directory of the yum that is “/etc/yum.repos.d“.

<img width="768" height="359" alt="image" src="https://github.com/user-attachments/assets/39aeabae-faca-4c9b-8c1e-c28c99ac132f" />

Here we can see all the default yum repos by doing ‘ls‘. If you don’t know the usage of ls, Please click on the link to learn that first.

Before creating a repo file, We have to get our dvd link or path where all the softwares are available in our system. For that, We have to run “df -h” command.

<img width="768" height="436" alt="image" src="https://github.com/user-attachments/assets/173ae3be-e1ce-4ebb-b1d4-ca8591f5931b" />

Now, We have to [copy the path](https://rootlearning.in/) of the dvd that would be in front of /dev/sr0 filesystem that is “/run/media/test/CentOS-Stream-9-BaseOS-x86_64“. For downloading CentOS iso, Please click on CentOS 9 minimal iso.

Next, We have to create a repo file at “/etc/yum.repos.d” with the extension repo for the file. We will create a repo file with the help of vim with name “linux.repo“. If you don’t know how to use vim editor, Please learn it in a minute from Basic commands for CentOS 9.

<img width="768" height="440" alt="image" src="https://github.com/user-attachments/assets/a2cec694-a870-4387-8e5a-28924e4b99c6" />

It is time to provide the name, URL and signature check to the file. We will configure the yum with the bare minimum requirements that will help in installing the software. If you want to go for advance entries then comment below and we will create a new post for advance yum configuration.

<img width="768" height="412" alt="image" src="https://github.com/user-attachments/assets/ed7e99a7-ade2-47fe-970d-f875faf49241" />

In the above screenshot, This is the content of yum repo file that we have created. There are two URL’s that contain all the softwares with the names AppStream and BaseOS. First, There is name of the repo URL that we have given as ‘dvd1‘ and ‘dvd2‘ respectively. Second field is ‘baseurl‘ that is the link from where the software would be install by yum. We have to put the dvd link we have copied earlier with the format “baseurl=file://‘. Third field is about the signature check from the software authorities and it is written as ‘gpgcheck‘. gpgcheck has two values 0 and 1, Where 0 is disabled for checking and 1 is for enabling the check.

Now, We will check the yum configuration by installing httpd software by yum.

<img width="768" height="414" alt="image" src="https://github.com/user-attachments/assets/2120a43a-8cb8-4f0d-a9e2-b6d022522fd9" />

<img width="768" height="439" alt="image" src="https://github.com/user-attachments/assets/ef7610a9-c48b-4748-a403-18e380855bfd" />

As we can see that httpd software is installed in our system with the help of our repository. That’s how we can do yum configuration for our system.

Q. What is YUM?
A. YUM (Yellowdog Updater Modified) is a package manager for RPM-based distributions like CentOS, Fedora, and Red Hat Enterprise Linux (RHEL). It simplifies the process of installing, updating, and managing software packages.

Q. Where is the yum configuration file located?
A. The main configuration file for yum is located at “/etc/yum.conf".

Q. What are yum repositories?
A. Yum repositories are storage locations where RPM packages are kept. Yum uses these repositories to install and update packages on the system. Repositories can be local or remote.

Q. How can I list all enabled repositories?
A. You can list all enabled repositories using the command:
yum repolist
