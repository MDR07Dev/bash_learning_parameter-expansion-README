# Bash & Linux Quick Reference

Quick notes and examples from the Bash/Linux practice session.

---

## 1. `cd` — Change Directory

`cd` is used to move between directories in Linux.

### Basic syntax

```bash
cd /path/to/directory
```

### Common examples

```bash
cd /etc
```
Go to `/etc`.

```bash
cd /var/log
```
Go to `/var/log`.

```bash
cd ..
```
Move one directory up.

```bash
cd ~
```
Go to the current user's home directory.

```bash
cd
```
Also goes to the user's home directory.

```bash
cd -
```
Go back to the previous directory.

| Command | Meaning |
|---|---|
| `cd /path` | Go to specified directory |
| `cd ..` | Go one level up |
| `cd ~` | Go to home directory |
| `cd` | Go to home directory |
| `cd -` | Go to previous directory |

---

# 2. Bash Parameter Expansion

Parameter expansion allows us to provide default values, assign defaults, or generate errors when variables are missing.

## `${variable:-default}`

Use a default value if the variable is unset or empty. It **does NOT save** the default value into the variable.

```bash
#!/bin/bash

unset ticket_id

echo "Ticket ID: ${ticket_id:-N/A}"
echo "Afterward: $ticket_id"
```

Output:

```text
Ticket ID: N/A
Afterward:
```

`:-` means: if `ticket_id` is unset or empty, temporarily use `N/A`. The variable itself remains unset/empty.

---

# 3. Bash `${variable:=default}`

Use a default value and assign it to the variable.

```bash
#!/bin/bash

unset ticket_id

echo "Ticket ID: ${ticket_id:=N/A}"
echo "Afterward: $ticket_id"
```

Output:

```text
Ticket ID: N/A
Afterward: N/A
```

Bash effectively assigns:

```bash
ticket_id="N/A"
```

### `:-` vs `:=`

| Syntax | Uses default | Saves default |
|---|---:|---:|
| `${ticket_id:-N/A}` | ✅ | ❌ |
| `${ticket_id:=N/A}` | ✅ | ✅ |

**Memory trick:**

```text
:-  → Use fallback
:=  → Assign fallback
```

---

# 4. Bash `${variable:?error}`

Used when a variable **must exist**. If the variable is unset or empty, Bash prints an error and returns a **non-zero exit status**.

```bash
#!/bin/bash

echo "Checking database password..."

: "${db_password:?db_password is required}"

echo "Password check passed."
```

The `:` is a Bash **no-op** command. It allows the parameter expansion to perform the validation.

### Test 1 — Variable Unset

```bash
unset db_password
./check_password.sh
```

Possible result:

```text
Checking database password...
./check_password.sh: line 5: db_password: db_password is required
```

Check the exit status:

```bash
echo $?
```

Example: `1` (non-zero).

The `Password check passed.` line is not executed.

### Test 2 — Variable Set

```bash
export db_password="secret123"
./check_password.sh
```

Output:

```text
Checking database password...
Password check passed.
```

Then:

```bash
echo $?
```

Output:

```text
0
```

---

# 5. Parameter Expansion Cheat Sheet

```bash
${var:-default}
```
Use `default` when `var` is unset or empty. **Doesn't assign.**

```bash
${var:=default}
```
Use `default` when `var` is unset or empty. **Assigns the default to `var`.**

```bash
${var:?error message}
```
If `var` is unset or empty: **print error + return non-zero status.**

### One-line memory trick

```text
:-  → Use it
:=  → Save it
:?  → Require it
```

---

# 6. Terminal Copy & Paste — VMware / Ubuntu

For copying text between a Windows host and an Ubuntu VM in VMware Workstation:

### Ubuntu Terminal

Copy:

```text
Ctrl + Shift + C
```

Paste:

```text
Ctrl + Shift + V
```

Important: `Ctrl + C` normally **interrupts/stops a running command** in a Linux terminal; it is not the normal terminal copy shortcut.

### VMware Workstation

For host ↔ guest clipboard integration:

**VM → Settings → Options → Guest Isolation**

Enable:

- Enable copy and paste
- Enable drag and drop

Ubuntu can use:

```bash
sudo apt update
sudo apt install open-vm-tools open-vm-tools-desktop -y
sudo reboot
```

Check the service:

```bash
systemctl status open-vm-tools
```

---

# 7. SSH Key Quick Reference

List SSH files:

```bash
ls -la ~/.ssh/
```

Common keys:

```text
id_ed25519
id_ed25519.pub

id_rsa
id_rsa.pub
```

### Remove an Ed25519 key

```bash
rm ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.pub
```

### Remove an RSA key

```bash
rm ~/.ssh/id_rsa ~/.ssh/id_rsa.pub
```

### `authorized_keys`

On an SSH server, authorized public keys are normally stored in:

```text
~/.ssh/authorized_keys
```

To remove a public key:

```bash
nano ~/.ssh/authorized_keys
```

Find the corresponding key and delete that line.

### Important distinction

```bash
ssh-keygen -R <server-ip>
```

removes the server's entry from the **local `known_hosts`** file.

It does **NOT** remove your public key from the server's:

```text
~/.ssh/authorized_keys
```

---

# Bash Concepts to Remember

```text
cd
↓
Change directory

${var:-default}
↓
Use default, don't save

${var:=default}
↓
Use default and save

${var:?error}
↓
Require variable; error if missing

Ctrl + Shift + C
↓
Copy from Linux terminal

Ctrl + Shift + V
↓
Paste into Linux terminal

Ctrl + C
↓
Interrupt running command
```

---

## Practice Commands

```bash
unset ticket_id
echo "${ticket_id:-N/A}"
echo "$ticket_id"
```

Then:

```bash
unset ticket_id
echo "${ticket_id:=N/A}"
echo "$ticket_id"
```

Then:

```bash
unset db_password
: "${db_password:?Password is required}"
echo "This line should not execute"
```

Finally:

```bash
export db_password="mypassword"
: "${db_password:?Password is required}"
echo "This line should execute"
```

---

## Key Bash Principle

When learning Bash, always ask:

> **Am I only using a value, or am I modifying the variable?**

For example:

```bash
${ticket_id:-N/A}
```

**uses** `N/A` without assigning it.

```bash
${ticket_id:=N/A}
```

**assigns** `N/A` to `ticket_id`.

That small difference is extremely important when writing reliable shell scripts.
