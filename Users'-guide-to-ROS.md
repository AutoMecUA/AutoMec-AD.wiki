## Running ROS over Multiple Machines
### Steps
1. Get both PCs local IP: Run `hostname -I` for a computer's local IP on the current network
2. Add the following lines to the file ~/.bashrc (replacing the content within brackets with the IP addresses provided by the ones provided previously, deleting the brackets thereafter): <br>
```
export ROS_MASTER_URI=http://<IP address of the computer running the ROS master (server)>:11311
export ROS_IP= <IP address of the current computer>
```

3. Save and exit the editor (if used), then reload the bash using the `bash` command.
