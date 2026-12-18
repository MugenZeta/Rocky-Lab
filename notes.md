I am learning the linux RHEL to pratice system administration and security.

I have use AI to make script to facilitate real life scenarios I would encounter at the enterprise level. I will learn how to navigate the system and solve problems.

This is my journey week by week.

# 12/2/2026
## I received a ticket about a service not working. 
1. I started my investigatation by attemping to emulate the problem.
2. The result was an access denied error. This was my first clue to solve the issue.
3. I ran the ```journalctl -n 10``` to view the output of the previous command.
4. I changed directiory until I found the ```Lab``` folder.
5. I then ran into my first lesson and road block. The folder the app was stored in was inaccessable. While I was familar with the ability to change files I was unaware that you could do the same to a folder.
6. After speeding about 3 hours using the RHEL documentation to find out how to change folder permissions I found that I needed to type ```sudo chmod 0755 {foldername}``` to get access to the folder.
7. I ```cd {folder}``` to see if I now had access to the folder. I was let in. Now all I need to do was five the app service file the correct permissions.
8. I checked the documentation so that I could find the correct combination for this file to readable to certain users, but not available to everyone.
9. After about 6 combinations I found that the commmand ```sudo chmod 0741 {file Name}``` did the trick.
10. I went back and test the service by using both the ```sudo systemctl start {service}``` and ```sudo systemctl stop {service}``` to make sure the app was working as intended.
11. After checking the logs of and the output of the console I found that I had successfully solved the issue.

# 12/17/2026
## I have a ticket about both users in a team being unable to access each others files to edit them in the shared folder.
The 2 people Carol and Bob


