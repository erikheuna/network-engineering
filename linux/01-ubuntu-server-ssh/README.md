# Linux Lab 1: Ubuntu Server, Key-Based SSH, Users and Permissions

[Series index](../../README.md) · [Linux labs](../README.md)

📝 LinkedIn article: [FR](#) · [EN](#)

| File | Content |
|---|---|
| `configs/ssh-client-config.txt` | Windows `~/.ssh/config` entry (shortcut to the VM) |
| `configs/10-hardening.conf` | Server-side setting that disables password login |
| `images/` | Screenshots |

**Level:** Beginner
**Tools:** VirtualBox, Ubuntu Server 26.04.1 LTS, PowerShell (Windows)
**Objective:** Install a Linux server in a virtual machine, connect to it remotely over SSH with a key, then create users, a group and a shared folder with correct permissions.
**Estimated time:** 2–3 hours

---

## 1. The virtual machine

Create a VirtualBox VM named `server-ubuntu`: 2 GB RAM, 2 CPUs, 20 GB disk, with the Ubuntu Server ISO. Tick "Skip Unattended Installation" and follow the installer.

### Networking: NAT plus a port forward

The default **NAT** mode gives the VM an internal address (`10.0.2.15`) and Internet access through the host, but the host cannot reach the VM directly. A **port forward** fixes that (VM powered off): *Settings → Network → Adapter 1 → Advanced → Port Forwarding*.

| Name | Protocol | Host IP | Host port | Guest port |
|---|---|---|---|---|
| SSH | TCP | 127.0.0.1 | 2222 | 22 |

Anything arriving on port 2222 of the PC is sent to port 22 (SSH) of the VM. Binding to `127.0.0.1` keeps it reachable from the PC only.

> **Why not bridged mode?** It depends on the network (Ethernet or Wi-Fi adapter, DHCP available or not). On a network with fixed addressing and no DHCP, the VM stayed without an IPv4 address. NAT works everywhere.

```
ip -4 address show
ping -c 3 8.8.8.8
```

| Command | What it does |
|---|---|
| `ip -4 address show` | Shows the machine's IPv4 addresses. Expect `10.0.2.15/24` on `enp0s3`. |
| `ping -c 3 8.8.8.8` | Sends 3 test packets to a Google server to check Internet access. |

![IP address in NAT mode](images/vm-ip-nat.png)

---

## 2. Update the system

```
sudo apt update
sudo apt upgrade
```

| Command | What it does |
|---|---|
| `sudo` | Runs the command with administrator rights. The password may not echo as you type. |
| `apt update` | Downloads the list of available packages. Installs nothing. |
| `apt upgrade` | Installs updates for the packages already present. |

Console keyboard (the console starts as QWERTY):

```
sudo loadkeys fr
sudo dpkg-reconfigure keyboard-configuration
sudo setupcon
```

| Command | What it does |
|---|---|
| `loadkeys fr` | Loads the French layout for the current session. |
| `dpkg-reconfigure keyboard-configuration` | Menu-driven assistant to make it permanent. |
| `setupcon` | Applies the console configuration without rebooting. |

---

## 3. Install the SSH server

```
sudo apt install openssh-server
systemctl status ssh.socket
```

| Command | What it does |
|---|---|
| `apt install openssh-server` | Installs the SSH server. |
| `systemctl status ssh.socket` | Shows the socket that watches port 22. Expect `active (listening)`. |

**Socket activation:** on Ubuntu, `ssh.service` may show `inactive (dead)` while everything is fine. `ssh.socket` listens on port 22 and starts the service on the first connection.

![ssh.socket listening](images/ssh-socket-listening.png)

---

## 4. Connect from Windows

In PowerShell:

```
ssh -p 2222 erik@127.0.0.1
```

| Part | What it does |
|---|---|
| `ssh` | The secure remote login program. |
| `-p 2222` | Uses the forwarded port. |
| `erik@127.0.0.1` | User `erik` on the PC's local address, forwarded to the VM. |

On the first connection SSH shows *The authenticity of host ... can't be established* and asks you to confirm the server key **fingerprint**. Answer `yes`: it is stored in `known_hosts`, and SSH warns you if it ever changes.

![First SSH connection](images/ssh-first-connection.png)

---

## 5. Key-based login

A key pair: the **private** key stays on your PC (never share it), the **public** key goes on the server.

> If you already have a key (for example for GitHub), do not rerun `ssh-keygen` with the default path: it would offer to **overwrite** it. Create a separate key with `-f`.

```
ssh-keygen -t ed25519 -f $env:USERPROFILE\.ssh\id_ed25519_lab -C "erik-lab-ubuntu"
type $env:USERPROFILE\.ssh\id_ed25519_lab.pub | ssh -p 2222 erik@127.0.0.1 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

| Part | What it does |
|---|---|
| `-t ed25519` | A modern, secure key type. |
| `-f ...\id_ed25519_lab` | A distinct file name, so the other key is untouched. |
| `-C "..."` | A comment to recognise the key. |
| `type ...pub \|` | Prints the public key and pipes it to the next command. |
| `mkdir -p ~/.ssh` | Creates the `.ssh` folder if missing. |
| `chmod 700 ~/.ssh` | Folder accessible by you only. |
| `cat >> ~/.ssh/authorized_keys` | Appends the key to the list of authorised keys. |
| `chmod 600 ...authorized_keys` | File readable and writable by you only. SSH rejects files that are too open. |

Shortcut in `~/.ssh/config` (see [`configs/ssh-client-config.txt`](configs/ssh-client-config.txt)), then connect with `ssh lab-ubuntu`:

![Key login with passphrase](images/ssh-key-login.png)
![SSH client config](images/ssh-client-config.png)

---

## 6. Disable password login

> Keep your current SSH session open and test from a second window.

```
echo "PasswordAuthentication no" | sudo tee /etc/ssh/sshd_config.d/10-hardening.conf
sudo sshd -t
sudo sshd -T | grep -i passwordauthentication
sudo systemctl restart ssh
```

| Command | What it does |
|---|---|
| `echo "..." \| sudo tee <file>` | Writes the line into a setting file, with admin rights. |
| `sshd_config.d/10-hardening.conf` | A drop-in file (the main file stays untouched). The `10-` prefix makes it load first: the first value found wins. |
| `sshd -t` | Checks the syntax. No output means valid. |
| `sshd -T \| grep -i passwordauthentication` | Shows the effective value. Expect `passwordauthentication no`. |
| `systemctl restart ssh` | Restarts the SSH server so it rereads its configuration. |

![Hardening applied](images/ssh-hardening.png)

**Test from PowerShell on Windows** (not inside the VM):

```
ssh -o PubkeyAuthentication=no -p 2222 erik@127.0.0.1
```

Expected: `Permission denied (publickey).` The server no longer even offers a password prompt.

![Password login refused](images/ssh-password-denied.png)

> Run inside the VM, the same test gives `Connection refused`: port 2222 only exists on the Windows host. Always check the prompt (`PS C:\...>` is Windows).

---

## 7. Users and groups

```
whoami
id
sudo adduser alice
sudo groupadd equipe
sudo usermod -aG equipe erik
sudo usermod -aG equipe alice
getent group equipe
```

| Command | What it does |
|---|---|
| `whoami` | Prints your user name. |
| `id` | Prints your user ID (`uid`), primary group (`gid`) and all groups. |
| `adduser alice` | Creates user `alice` and `/home/alice`. The name and phone questions are optional. |
| `groupadd equipe` | Creates the group `equipe` ("team"). |
| `usermod -aG equipe erik` | Adds `erik` to the group. **`-a` is essential**: without it, `-G` replaces all the user's groups, `sudo` included. |
| `getent group equipe` | Shows the group and its members: `equipe:x:1002:erik,alice`. |

Group membership applies at the **next login**: `exit`, reconnect, then `id` shows `1002(equipe)`.

![whoami and id](images/whoami-id.png)
![Users and groups](images/users-and-groups.png)

---

## 8. Permissions

```
sudo mkdir /srv/projet
sudo chown erik:equipe /srv/projet
sudo chmod 770 /srv/projet
ls -ld /srv/projet
sudo -u nobody ls /srv/projet
```

| Command | What it does |
|---|---|
| `mkdir /srv/projet` | Creates the shared folder. |
| `chown erik:equipe /srv/projet` | Sets the owner (`erik`) and owning group (`equipe`). |
| `chmod 770 /srv/projet` | Owner and group: full access. Others: none. |
| `ls -ld /srv/projet` | Shows the folder itself (`-d`). |
| `sudo -u nobody ls /srv/projet` | Runs `ls` as `nobody` (neither owner nor group member): `Permission denied`. |

**Reading `drwxrwx---`:** `d` = directory; then three triplets for **owner**, **group**, **others**, each with `r` (read), `w` (write), `x` (execute, or enter a directory). Numerically `r`=4, `w`=2, `x`=1, so `770` means owner 7, group 7, others 0.

![Permissions and denied access](images/permissions.png)

### The group pitfall and the setgid bit

A file created in the folder gets its creator's **primary group**, not the folder's group:

```
touch /srv/projet/rapport.txt
ls -l /srv/projet
```

Result: `-rw-rw-r-- 1 erik erik ...`. `alice` can read it but not write to it. The fix is the **setgid** bit on the folder:

```
chmod 2770 /srv/projet
ls -ld /srv/projet
touch /srv/projet/rapport2.txt
chgrp equipe /srv/projet/rapport.txt
```

| Command | What it does |
|---|---|
| `chmod 2770` | Adds `2` (setgid): new files inherit the **folder's group**. `ls -ld` shows `drwxrws---` (the `s`). |
| `chgrp equipe <file>` | Changes the group of an existing file (setgid does not affect old files). |

**Test as alice:**

```
su - alice
cd /srv/projet
echo "Bonjour de la part d'alice" >> rapport2.txt
cat rapport2.txt
exit
```

| Command | What it does |
|---|---|
| `su - alice` | Opens a session as alice (asks for her password). |
| `echo "..." >> file` | Appends a line (`>>` appends, `>` would overwrite). |

![setgid and alice's test](images/setgid-and-alice.png)

---

## 9. Pitfalls

1. **Wrong network mode.** Bridged mode on a fixed-address network, or on the wrong adapter, leaves the VM without an IPv4 address. NAT plus a port forward avoids it.
2. **`ssh.service` "inactive (dead)".** Normal: `ssh.socket` starts it.
3. **`Connection reset` right after boot.** The VM is still starting: wait 1–2 minutes.
4. **Testing in the wrong place.** `127.0.0.1:2222` only exists on the Windows host.
5. **Overwriting an existing key.** Use `-f` for a dedicated key.
6. **`usermod -G` without `-a`** removes the other groups.
7. **Creator's primary group.** Without setgid, files in a shared folder do not get the folder's group.
8. **Typos in paths** (`/src` instead of `/srv`): the error quotes the path, so reread it.
9. **Weak password** (`alice123`): acceptable in a closed lab with password login disabled, never on a real server.

---

## 10. Daily use

1. VirtualBox: *Start → Start without GUI*.
2. Wait 1–2 minutes.
3. PowerShell: `ssh lab-ubuntu`.
4. Shut down cleanly with `sudo poweroff`.

Optional cleanup: `sudo deluser --remove-home alice`.

---

## 11. Key takeaways

- Linux servers are managed remotely, from the command line.
- An **SSH key** beats a password, and password login can be disabled.
- Always test an access change **with a second session open**.
- Linux permissions: owner, group, others, each with `r`, `w`, `x`.
- Shared folder recipe: a group, `chmod 2770` (setgid), `chown :group`.

## 12. What's next

Next Linux labs: the filesystem layout, services with `systemctl`, logs with `journalctl`, first Bash scripts.
