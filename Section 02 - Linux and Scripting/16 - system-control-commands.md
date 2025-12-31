# Objectives

- Understand the purpose and syntax of the `systemctl` command for managing Linux services (daemons).
- Learn to perform key service actions: start, stop, restart, enable, disable, and status.
- specific application of `systemctl` to control the Nginx web server.
- Verify the web server's functionality using the EC2 instance's public IP address.
- Prepare for website deployment by downloading a static website template.

# Instructions

1.  **Check Service Status**
    - Use the command `systemctl status nginx` to check the current state of the Nginx service.
    - Observe the output; if it says "inactive (dead)", the service is not running.

2.  **Start the Service**
    - Execute `systemctl start nginx` to start the web server.
    - *Note: This command starts the service immediately for the current session.*

3.  **Verify Service is Running**
    - Run `systemctl status nginx` again.
    - Confirm the output shows "active (running)" to ensure the start command was successful.

4.  **Test Web Server Accessibility**
    - Navigate to the AWS Management Console and locate your EC2 instance.
    - Copy the **Public IP address** of the instance.
    - Open a web browser, paste the IP address, and hit Enter.
    - Verify that the "Welcome to nginx" (or default) page loads, confirming the server is accessible.

5.  **Understand Additional Actions**
    - **Stop:** `systemctl stop nginx` - Immediately stops the running service.
    - **Restart:** `systemctl restart nginx` - Stops and then starts the service (useful for applying configuration changes).
    - **Enable:** `systemctl enable nginx` - Configures the service to start automatically when the system boots (similar to Windows startup services).
    - **Disable:** `systemctl disable nginx` - Prevents the service from starting automatically at boot.

6.  **Prepare Website Content (Next Steps)**
    - Locate a free static website template source (e.g., an open-source template site).
    - Download the desired template zip file to your local machine.
    - Unzip the file to verify the contents (HTML/CSS files) that will later be moved to the Nginx server.

# Common Pitfalls & Troubleshooting

- **Start vs. Enable:** Remember that `start` only runs the service *now*. If you want it to survive a reboot, you must also use `enable`.
- **Public IP Access:** If the browser times out when accessing the Public IP, check your EC2 Security Group settings to ensure **HTTP (port 80)** is allowed from your IP (or 0.0.0.0/0).
- **Sudo Privileges:** Most `systemctl` commands require root privileges. If you get a "permission denied" error, prepend `sudo` to the command (e.g., `sudo systemctl start nginx`).
