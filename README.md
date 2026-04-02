# Immich SD Card Auto-Importer

An event-driven, zero-touch media ingestion pipeline. This system automatically detects an SD card insertion, mounts it read-only, organizes photos by **Year/Month**, syncs them to an Immich external library on an NFS share, and triggers an Imimch external library scan.

## Architecture
* **Hardware:** Physical USB SD Card Reader passed through to a Proxmox VM
* **OS:** Debian
* **Trigger:** `udev` rule filters for USB storage devices and starts a `systemd` template service
* **Logic:** A Bash script uses `rsync` with `--chown` to ensure TrueNAS permissions match Immich's requirements
* **API:** Hits Immich REST API to refresh the library and sends a POST notification to a custom webhook

---

## Prerequisites

1.  **Debian VM:** A minimal install with a fixed IP address
2.  **Sudo Access:** The `debian` user must have passwordless sudo access:
    * `echo "debian ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/debian`
3.  **Proxmox Passthrough:** * Go to **VM > Hardware > Add > USB Device**
    * Select **Use USB Port** and pick the port for your card reader.
4.  **Ansible:** Installed on your local machine (laptop)

---

## Setup & Deployment

### 1. Install Dependencies

Install the required Ansible collections on your local machine:
```bash
ansible-galaxy install -r requirements.yml
```

### 2. Configure Secrets

The configuration files are ignored by Git. Create them from the provided examples:
```bash
cp config.example.yml config.yml
cp inventory.example.ini inventory.ini
```
Edit `config.yml` with your Immich API Key, Library UUID, and NFS paths. Edit `inventory.ini` with your VM's IP address

### 3. Run the Playbook
Deploy the entire stack to the VM:
```bash
ansible-playbook -i inventory.ini playbook.yml
```

---

## Usage

1.  **Plug in SD card:** The `udev` rule detects the new partition
2.  **Automatic Import:** The systemd service starts `import-media.sh`
3.  **Monitor Progress:** You can watch the logs in real-time on the VM:
    ```bash
    journalctl -u sd-import@* -f
    ```
4.  **Completion:** You will receive a notification via your configured webhook once the `umount` command is successful. **It is then safe to remove the card.**

---

## File Structure
* `playbook.yml`: Main automation logic
* `requirements.yml`: Ansible collection dependencies (`ansible.posix`)
* `templates/99-sd-import.rules`: Hardware detection logic (ignores internal drives)
* `templates/import-media.sh.j2`: The main ingestion and organization script
* `templates/sd-import@.service`: Systemd unit template

---

## Security & Safety
* **Non-Destructive:** Files are **never** deleted from the SD card
* **Read-Only:** The SD card is mounted with `-o ro` to prevent accidental corruption
* **Idempotent:** Running the playbook multiple times will only update changed files. `rsync` will skip files that already exist on the destination

---

## Troubleshooting
* **DNS Issues:** If `apt` fails, ensure your VM can ping `google.com`. You may need to manually set `nameserver 1.1.1.1` in `/etc/resolv.conf`
* **Mount Failure:** Check `lsblk` to ensure the SD card is assigned as a USB device (usually `sdb` or `sdc`) and not the system drive (`sda`)
