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

----------------------------------------------------

Let’s do it **step by step** (technically precise, with Linux mindset) for a **Raspberry Pi 4B running Raspberry Pi OS Bookworm** (which uses **`network-manager`** by default now, instead of old `dhcpcd` or only `/etc/network/interfaces`).

---

# ✅ Step 1: Check which network tool is active

On Bookworm, Raspberry Pi OS uses **NetworkManager**.
Check with:

```bash
nmcli device
```

You will see something like:

```
DEVICE  TYPE      STATE      CONNECTION
eth0    ethernet  connected  Wired connection 1
wlan0   wifi      connected  YourWiFiName
```

---

# ✅ Step 2: Configure Wi-Fi (if using Wi-Fi)

### Using `nmcli`

Example to set Wi-Fi:

```bash
nmcli dev wifi list
```

Find your SSID, then:

```bash
nmcli dev wifi connect "YourWiFiSSID" password "YourPassword"
```

---

# ✅ Step 3: Configure static IP for Ethernet (eth0)

### Example: Set static IP 192.168.1.50

```bash
nmcli con show
```

Find the connection name, usually `Wired connection 1`.

Then:

```bash
nmcli con modify "Wired connection 1" ipv4.addresses 192.168.1.50/24
nmcli con modify "Wired connection 1" ipv4.gateway 192.168.1.1
nmcli con modify "Wired connection 1" ipv4.dns "8.8.8.8 1.1.1.1"
nmcli con modify "Wired connection 1" ipv4.method manual
nmcli con up "Wired connection 1"
```

---

# ✅ Step 4: Check

```bash
ip addr show
```

Or:

```bash
nmcli dev show
```

---

# ✅ Step 5: Disable old `dhcpcd` (optional)

On Bookworm, `dhcpcd` is usually disabled by default. If still running:

```bash
sudo systemctl disable dhcpcd
sudo systemctl stop dhcpcd
```

---

# ✅ Step 6: Reboot and verify

```bash
sudo reboot
```

After reboot:

```bash
ping 8.8.8.8
ping google.com
```

------------------------------------

# ✅ Using `nmtui`

## 1️⃣ Install (if not already installed)

On Raspberry Pi OS Bookworm, it’s usually **already installed**. If not, run:

```bash
sudo apt update
sudo apt install network-manager
sudo apt install network-manager-gnome
sudo apt install nmtui
```

---

## 2️⃣ Launch

```bash
sudo nmtui
```

After this, a simple text-based menu will appear, looking like this:

```
┌───────────────────────────────┐
│          NetworkManager TUI   │
├───────────────────────────────┤
│ Activate a connection         │
│ Set system hostname           │
│ Edit a connection             │
│ Quit                           │
└───────────────────────────────┘
```

---

## 3️⃣ Select "Edit a connection"

* Choose your Ethernet or Wi-Fi connection.
* For Ethernet, you can set **Automatic (DHCP)** or **Manual** (static IP).
* For Wi-Fi, you can enter SSID and password.

---

## 4️⃣ Save and exit

After making changes, choose **Save**, then exit `nmtui`.
Then run:

```bash
sudo systemctl restart NetworkManager
```

or

```bash
nmcli con up "<connection name>"
```

---

# ✅ Check status

```bash
nmcli dev show
```

or

```bash
ip addr
```

---

# 💬 **Short explanation**

* With `sudo nmtui`, you get a simple, easy-to-use text-based interface inside the terminal (kind of like a menu GUI).
* You can see and edit all your connections easily.
* You can configure both Wi-Fi and Ethernet.
* After saving, you’re done! 😁

---

---------------------------------

<html>
<body>
<p>✅ Alright! Now I’ll explain <strong>exactly and step by step</strong> how to <strong>disable Wi-Fi at boot</strong> (on Raspberry Pi OS Bookworm, using NetworkManager).</p>
<p>I’ll write all methods so you can choose whichever you prefer.</p>
<hr>
<h1>🟢 ✅ <strong>Method 1: Disable using NetworkManager</strong></h1>
<h2>1️⃣ Open terminal</h2>
<pre><code class="language-bash">sudo nmcli radio wifi off
</code></pre>
<p>This command <strong>turns Wi-Fi off</strong>, but it will turn back on after a reboot unless we permanently disable it.</p>
<hr>
<h2>2️⃣ Prevent automatic re-enabling</h2>
<pre><code class="language-bash">sudo nmcli networking off
</code></pre>
<p>This completely turns off the entire networking stack, but usually you don’t want this since it also disables Ethernet.</p>
<hr>
<h2>3️⃣ Only disable Wi-Fi permanently</h2>
<p>To permanently disable Wi-Fi, create a config file:</p>
<pre><code class="language-bash">sudo nano /etc/NetworkManager/conf.d/disable-wifi.conf
</code></pre>
<p>Add this inside:</p>
<pre><code>[device]
wifi.scan-rand-mac-address=no
wifi.disabled=true
</code></pre>
<p>Save and exit (<code inline="">Ctrl+O</code>, Enter, <code inline="">Ctrl+X</code>).</p>
<p>Then restart NetworkManager:</p>
<pre><code class="language-bash">sudo systemctl restart NetworkManager
</code></pre>
<hr>
<h1>🟠 ✅ <strong>Method 2: Blacklist the Wi-Fi kernel module</strong></h1>
<p>This is a deeper method that completely prevents Wi-Fi from loading (hardware-level disable).</p>
<h2>1️⃣ Open blacklist file</h2>
<pre><code class="language-bash">sudo nano /etc/modprobe.d/raspi-blacklist.conf
</code></pre>
<h2>2️⃣ Add these lines</h2>
<pre><code>blacklist brcmfmac
blacklist brcmutil
</code></pre>
<p>Save and exit.</p>
<h2>3️⃣ Reboot</h2>
<pre><code class="language-bash">sudo reboot
</code></pre>
<p>✅ Now the Wi-Fi kernel module will not load at all (check with <code inline="">lsmod</code>), and power consumption will also decrease.</p>
<hr>
<h1>🔵 ✅ <strong>Method 3: Disable in <code inline="">config.txt</code> (firmware level, for some models)</strong></h1>
<p>This is a firmware-level method, usually not necessary but included for completeness.</p>
<h2>1️⃣ Open boot config</h2>
<pre><code class="language-bash">sudo nano /boot/config.txt
</code></pre>
<h2>2️⃣ Add this line</h2>
<pre><code>dtoverlay=disable-wifi
</code></pre>
<p>Save and reboot.</p>
<hr>
<h1>💬 <strong>Summary</strong></h1>

Method | Description | Suitable for
-- | -- | --
NetworkManager | Easy and software-level | If you might want to enable Wi-Fi again later
Blacklist | Deeper, hardware-level (module not loaded) | If you’re sure you won’t use Wi-Fi anymore
config.txt | Firmware-level | Special cases (e.g., maximum power saving)

