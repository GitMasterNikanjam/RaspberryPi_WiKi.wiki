Creating startup executable programs on a Raspberry Pi involves setting up a script or application to run automatically when the Raspberry Pi boots up. This can be useful for various purposes, such as running server software, automation tasks, or custom applications. Here's a step-by-step guide on how to create startup executable programs on a Raspberry Pi:

1. Choose the Program:
   Decide on the program or script you want to run at startup. Ensure that the program is installed and working on your Raspberry Pi.

2. Create the Script or Program:
   If you need to create a script or program, use a text editor or an integrated development environment (IDE) on your Raspberry Pi. Write the code for your program, save it with a .sh (for shell scripts) or .py (for Python scripts) extension, and make it executable.

   For example, you can create a shell script named "myscript.sh" and make it executable with the following command:
   ```bash
   chmod +x myscript.sh
   ```

3. Set the Script to Run at Startup:
   You have multiple options for running your script at startup, including using the crontab, systemd, or rc.local. I'll describe two common methods:

   a. Using `rc.local` (SysVinit):
      Edit the `/etc/rc.local` file using a text editor like `nano`:
      ```bash
      sudo nano /etc/rc.local
      ```
      Add the path to your script before the `exit 0` line:
      ```bash
      /path/to/your/script.sh
      ```
      Save the file and exit the text editor.

   b. Using `systemd` (recommended for newer Raspberry Pi models with Raspbian Buster or later):
      Create a service unit file for your script in the `/etc/systemd/system/` directory. For example, if your script is called "myscript.sh," create a file called "myscript.service":
      ```bash
      sudo nano /etc/systemd/system/myscript.service
      ```
      Add the following content to the service file:
      ```ini
      [Unit]
      Description=My Startup Script

      [Service]
      ExecStart=/path/to/your/script.sh
      Type=simple
      Restart=on-failure

      [Install]
      WantedBy=multi-user.target
      ```
      Save the file and exit the text editor.

4. Enable and Start the Service:
   For `systemd`, enable and start the service with the following commands:
   ```bash
   sudo systemctl enable myscript.service
   sudo systemctl start myscript.service
   ```

5. Reboot Your Raspberry Pi:
   To test that your script or program runs at startup, reboot your Raspberry Pi:
   ```bash
   sudo reboot
   ```

Your script or program should now run automatically at startup. Remember to replace "/path/to/your/script.sh" with the actual path to your script or program.

If you encounter any issues, check the logs for any error messages using the following command for `systemd`:
```bash
journalctl -xe
```

Setting up startup programs can vary slightly depending on your Raspberry Pi's configuration and operating system, but these general steps should help you get started.