# Skyline - Getting started

***Note**: This user guide is a work in progress. We will be adding more to it as parts of the project are completed.*

## Viewing Virtual Machines
![Virtual machine list page](https://github.com/dangelspencer/skyline/blob/master/User%20Guide/virtual_machine_list.png)
The virtual machine page displays a list of virtual machines created by the current user and some details for each machine including it's IP address, the machine type, and it's status.

![Virtual machine options](https://github.com/dangelspencer/skyline/blob/master/User%20Guide/virtual_machine_options.png)
For each virtual machine, there is a dropdown to access some actions, including starting the machine, stopping the machine, rebooting the machine, and deleting the machine. (NOTE: Deleting the virtual machine will remove it from the list)

## Creating a Virtual Machine
1. Navigate to the virtual machine management page
2. Click the add button in the top left hand corner  
3. The create virtual machine page will open 
![Create virtual machine page](https://github.com/dangelspencer/skyline/blob/master/User%20Guide/create_virtual_machine_page.png)
4. Enter the virtual machine name and select a package. Right now only lx containers and ubuntu images are supported.
![Create virtual machine page filled out](https://github.com/dangelspencer/skyline/blob/master/User%20Guide/create_virtual_machine_page_filled_out.png)
5. Check the virtual machines list page to see your new virtual machine. Click the "Start" icon to start the new vm.
![New virtual machine running](https://github.com/dangelspencer/skyline/blob/master/User%20Guide/new_virtual_machine_running.png)

## Editing your user account
The user edit page allows you to change certain details about your account, such as your password, name, and email.
![User edit page](https://github.com/dangelspencer/skyline/blob/master/User%20Guide/user_edit_page.png)
You can also upload ssh keys that will automatically be added to new virtual machines as you create them.
![User ssh keys options](https://github.com/dangelspencer/skyline/blob/master/User%20Guide/user_edit_with_ssh_key.png)

## FAQs
* My virtual machine doesn’t appear to be running, but it says it is on?
  * First, wait several minutes to allow the virtual machine to initialize fully. If after 5 minutes have passed, switch the virtual machine to off, and then refresh your browser page. When the page has refreshed, turn the virtual machine back on, and please give it a few more minutes to initialize. If at that point you are still unable to connect to your virtual machine, please contact support. 
* Can I change the operating system on my virtual machine?
  * No, once the virtual machine is created you are unable to change the operating system. You can delete or disable your virtual machine and create a new virtual machine with your desired operating system. You are able to change the specifications of your virtual machine at any time however, including RAM, CPU and adding additional storage drives.
* Can I change the server that my virtual machines are hosted on?
  * No, you cannot move virtual machines around. You would have to create a new virtual machine on another server from scratch.
* Can I add multiple virtual machines at the same time?
  * No, you are unable to batch add virtual machines at this time.
* Can I make default virtual machine settings for future virtual machine additions?
  * Yes, you can make default values for any of the configurable options for future virtual machine additions regardless of what server they are on.
