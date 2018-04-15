# Test Plan

Our test plan was a mix of automated and manual testing. For objects that we stored in our database, we had automated integration tests that ran automatically when the project started. Our tests ensured that we could create, edit, and delete users and ssh keys for each user.  
![User integration tests](https://github.com/dangelspencer/skyline/blob/master/User%20Guide/user_integration_tests.png)
Our manual testing for the virtual machine creation process involved running through the steps on the live site and then verifying that the new machine was running by sshing into it.  
![sshing into a virtual machine](https://github.com/dangelspencer/skyline/blob/master/User%20Guide/ssh.png)