# runc + Alpine Linux — Container from Scratch

Run a container using `runc` directly, no Docker daemon required.

---

## Prerequisites

```bash
which runc   # must be installed
```

---

## Setup

```bash
# 1. Create bundle structure
mkdir -p mycontainer/rootfs

# 2. Download and extract Alpine rootfs
wget https://dl-cdn.alpinelinux.org/alpine/v3.19/releases/x86_64/alpine-minirootfs-3.19.0-x86_64.tar.gz
tar -xvf alpine-minirootfs-3.19.0-x86_64.tar.gz -C ./mycontainer/rootfs

# 3. Generate OCI config
cd mycontainer
sudo runc spec

# 4. Run the container
sudo runc run mycontainer
```

---

## Fix: terminal error

If you get `cannot allocate tty` error:

```bash
sed -i 's/"terminal": true/"terminal": false/' config.json
```

Then to keep it running and exec into it:

```bash
# change args in config.json to sleep
sed -i 's|"sh"|"sleep", "999"|' config.json

sudo runc create mycontainer
sudo runc start mycontainer
sudo runc exec -t mycontainer /bin/sh
```

---

## Useful Commands

```bash
sudo runc list                          # list containers
sudo runc state mycontainer             # inspect state
sudo runc exec -t mycontainer /bin/sh   # shell into container
sudo runc kill mycontainer SIGKILL      # force stop
sudo runc delete mycontainer            # remove container
sudo rm -rf /run/runc/*                 # wipe all state
```

---

## Common Errors

| Error | Fix |
|---|---|
| `config.json not found` | `cd` into the bundle dir first |
| `rootless container requires user namespaces` | Use `sudo` |
| `cannot allocate tty` | Set `terminal: false` in config.json |
| `container already exists` | `sudo runc delete mycontainer` |
| `cannot start a container that has stopped` | Delete and recreate |
