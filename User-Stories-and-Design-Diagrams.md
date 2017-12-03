# User Stories

As a user, I want to be able to edit my account details so I can keep my contact information up to date.  
As a user, I want to be able to create virtual machine instances so I can use them for projects.  
As a user, I want to be able to delete virtual machine instances so they are no longer taking up space when I don't need them.  
As a user, I want to be able to create virtual networks so I can control how my virtual machine instances communicate with each other.  
As a user, I want to be able to create images so I can use them to quickly deploy virtual machine instances.  

# Design Diagrams
### Level 0
![Level 0](https://github.com/dangelspencer/skyline/blob/master/design_diagrams/D0%20(1).png)
The image shown here is that of our first design diagram, with little detail and abstraction. As you can see, a new user can access the application and will be directed to our account creation/signup page. When they have created an account, they then follow the same path as an existing user, and they will log in. When a user has logged in, they will be redirected to a page where they are able to manage their account details, as well as their virtual machine images, virtual networks, and running virtual machines. Changes made on the account management page will be saved in either a PostgreSQL database, or through the Triton DataCenter API.
  
  
### Level 1
![Level 1](https://github.com/dangelspencer/skyline/blob/master/design_diagrams/D1.png)
The image shown here is that of our second design diagram, with more detail than the first. A new user will start by reaching the signup page, and when they have entered the required information, they will be sent an account creation confirmation email and will be directed to the login page. From there, an existing user will enter their login details, if their information is incorrect, they will stay on the login page, and if it is correct they will be redirected to the default account page. On the default account page, a user will have the ability to edit their email and notification preferences, as well as create, manage, and delete settings on their virtual machines, virtual machine instances, and virtual networks. The changes made on this page that relate to the account details will save to a PostgreSQL database, and the changes made that relate to virtual machines and virtual networks will be sent to the Triton DataCenter API.
  
  
### Level 2
![Level 2](https://github.com/dangelspencer/skyline/blob/master/design_diagrams/D2.png)
The image shown here is that of our third design diagram, with the most detail. As you may notice, the signup and login pages are unchanged. The additional detail that we provide is in the default account page. In the account details section, in addition to changing a user’s email preferences, a user can also change their name, username, password, and contact email address. In the network list section, a user will be able to create or edit the name, description, public flag, and configuration of their virtual networks. In the virtual machine image section, a user will be able to create or edit the name, operating system, and public flag of their virtual machine images. In the virtual machine instances list section, a user will be able to create or edit the name, description, image (if they have any preconfigured in the virtual machine images section), number of virtual cores, amount of RAM, amount of storage space, and the network configuration of a virtual machine instance. The changes are then saved in the same way as we described on the previous design diagram.