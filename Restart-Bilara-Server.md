To be able to access, you will first need to establish credentials on the server by contacting the admin.

# Restart Bilara

There is no way to know if Bilara is working other than to test it on the front end. 

## Log into Bilara server
0. Establish through user report that Bilara is not working.
1. Log into the server
1. Attach to a tmux session with the following command:
     ```
     sudo -u bilara tmux attach
     ```
1. Enter your sudo password. You should then see something like this:

     <img width="690" height="128" alt="Bilara command prompt with history" src="https://github.com/user-attachments/assets/465cf8a7-df17-475c-ad83-15e45ae3f3ba" />

If you see the "pushing and pulling" screen, this means that the server is running—which does not automatically mean that Bilara is running.

## Stop and Restart Bilara Server

1. Stop the server: Press "Ctrl + C", several times if needed, until the process is aborted.
1. Restart the server: Type 
```
./server-command
```
 press "Enter".

Then it takes a while for the server to start. You can watch it set up all existing translation projects one after another. 

Then you will again see "pushing and pulling", and that is probably the point when Bilara is working again. Then you rejoice! :tada:

## Exit the tmux session

1. Press <kbd>Ctrl-b</kbd> then just <kbd>d</kbd> alone.