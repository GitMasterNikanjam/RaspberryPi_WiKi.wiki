To set a permanent IPv4 address for your Raspberry Pi on a network, you need to configure the network settings. This can be done by editing the `dhcpcd.conf` file, which is the DHCP client configuration file used by Raspberry Pi OS. Here are the steps to do this:

1. **Open the `dhcpcd.conf` file**:
    ```sh
    sudo nano /etc/dhcpcd.conf
    ```

2. **Add the following lines at the end of the file**:
    ```sh
    interface eth0
    static ip_address=192.168.1.100/24
    static routers=192.168.1.1
    static domain_name_servers=8.8.8.8 8.8.4.4
    ```

    Replace the values with those appropriate for your network:
    - `eth0` is the network interface you are configuring (use `wlan0` for Wi-Fi).
    - `192.168.1.100/24` is the static IP address you want to assign to your Raspberry Pi (adjust the IP and subnet mask as necessary).
    - `192.168.1.1` is the gateway (usually your router's IP address).
    - `8.8.8.8 8.8.4.4` are Google's public DNS servers; you can use different DNS servers if preferred.

3. **Save the changes** and exit the editor:
    - Press `Ctrl + X` to exit.
    - Press `Y` to confirm saving the changes.
    - Press `Enter` to write the changes to the file.

4. **Restart the `dhcpcd` service** to apply the changes:
    ```sh
    sudo systemctl restart dhcpcd
    ```

5. **Verify the static IP address**:
    ```sh
    ip addr show eth0
    ```

    You should see the static IP address you configured listed under the `eth0` (or `wlan0` if you're using Wi-Fi) interface.

Following these steps will set a permanent static IPv4 address for your Raspberry Pi. If you're configuring Wi-Fi, make sure you're connected to the correct Wi-Fi network and adjust the interface name accordingly.