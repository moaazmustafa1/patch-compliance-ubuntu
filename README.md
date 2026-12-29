# Ubuntu 24.04 Patch Compliance Assessment

## Project Overview

This project demonstrates a practical Linux patch management and compliance assessment using an Ubuntu 24.04 virtual machine running on Oracle VirtualBox.

The objective was to assess available software updates, simulate package upgrades, review proposed changes, and apply selected updates while keeping the environment safe and easy to verify.

## Environment

- **OS:** Ubuntu 24.04.3 LTS
- **Virtualization:** Oracle VirtualBox
- **VM Name:** ubuntu-course
- **Environment:** Disposable Virtual Machine
- **Snapshot:** `before-patching` (created before applying updates)

## Project Workflow

1. Refresh the APT package index.
2. List available software updates.
3. Simulate a full system upgrade without installing packages.
4. Review package versions and available updates.
5. Check for held packages.
6. Simulate upgrades for selected packages.
7. Apply only the selected updates.
8. Record package versions and patch results.

## Commands Used

### 1. Prepare the Working Directory

```bash
mkdir -p ~/patch-management
cd ~/patch-management
```

### 2. Identify the Operating System

```bash
cat /etc/os-release | tee os-info.txt
```

### 3. Refresh Package Index

```bash
sudo apt-get update 2>&1 | tee update.txt
```

### 4. Install Nginx

```bash
sudo apt-get install -y nginx
```

### 5. List Available Updates

```bash
apt list --upgradable 2>/dev/null | tee upgradable.txt
```

### 6. Simulate a Full Upgrade

```bash
apt-get -s upgrade | tee simulation.txt
```

### 7. Check Held Packages

```bash
apt-mark showhold | tee holds.txt
```

### 8. Review Selected Package Versions

```bash
PKGS="patch zstd python3-jwt"

apt-cache policy $PKGS | tee versions-before.txt
```

### 9. Simulate Selected Package Upgrades

```bash
apt-get -s install --only-upgrade $PKGS | tee simulation-selected.txt
```

### 10. Apply Selected Updates

```bash
sudo apt-get install --only-upgrade $PKGS | tee apply.txt
```

### 11. Verify Package Versions

```bash
apt-cache policy $PKGS libzstd1 | tee versions-after.txt
```

## Patch Compliance Results

The selected-package simulation identified four packages for upgrade:

- patch
- python3-jwt
- zstd
- libzstd1

**Simulation Summary:**

```plain
The following packages will be upgraded:
  libzstd1 patch python3-jwt zstd
4 upgraded, 0 newly installed, 0 to remove
and 245 not upgraded.
```

### Package Version Comparison

| Package     | Current Version       | Candidate Version      |
| ----------- | --------------------- | ---------------------- |
| patch       | 2.7.6-7build3         | 2.7.6-7ubuntu0.24.04.2 |
| python3-jwt | 2.7.0-1ubuntu0.1      | 2.7.0-1ubuntu0.6       |
| zstd        | 1.5.5+dfsg2-2build1.1 | 1.5.5+dfsg2-2ubuntu0.1 |
| libzstd1    | 1.5.5+dfsg2-2build1.1 | 1.5.5+dfsg2-2ubuntu0.1 |

## Held-back and failed updates

No manual holds were found. The 245 other packages were left out by choice, to keep the change small and easy to verify. Some of them are also security updates, so the VM is **not fully patch compliant**. Failures cannot be ruled out until `apply.txt` and the installed versions are checked.

## Maintenance Recommendations

Check for updates weekly and apply security updates promptly, urgent ones without waiting for the weekly window. Test them on a disposable VM first, take a snapshot, verify service health, and keep the logs. Schedule the remaining pending updates as the next patch cycle.
