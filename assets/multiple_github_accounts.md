Here is a clean, professionally structured guide you can save as a `README.md` or `GITHUB_SETUP.md` in your repository.

---

# Managing Multiple GitHub Accounts on macOS

This guide explains how to configure a Mac to handle a **Work** GitHub account as the default and a **Personal** account as a manual secondary option using SSH keys.

## 1. Generate SSH Keys

Generate unique keys for each identity. Use the `ed25519` algorithm for maximum security.

```bash
# Work (Default)
ssh-keygen -t ed25519 -C "work_email@company.com" -f ~/.ssh/id_ed25519_work

# Personal (Manual)
ssh-keygen -t ed25519 -C "personal_email@gmail.com" -f ~/.ssh/id_ed25519_personal

```

## 2. Add Keys to GitHub

Copy the **public** key for each account and add it to your [GitHub SSH Settings](https://github.com/settings/keys).

* **Work:** `pbcopy < ~/.ssh/id_ed25519_work.pub`
* **Personal:** `pbcopy < ~/.ssh/id_ed25519_personal.pub`

## 3. Create SSH Configuration

Create or edit your SSH config file (`~/.ssh/config`) to map the keys to specific hostnames.

```bash
touch ~/.ssh/config
chmod 600 ~/.ssh/config
nano ~/.ssh/config

```

**Paste the following:**

```text
# --- WORK (DEFAULT) ---
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_work

# --- PERSONAL (MANUAL) ---
Host mygithub.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_personal

```

## 4. Usage Workflow

### Cloning

* **Work:** Use the standard SSH URL.
`git clone git@github.com:org-name/repo.git`
* **Personal:** Replace `github.com` with `mygithub.com`.
`git clone git@mygithub.com:username/repo.git`

### Working with Existing Repos

If a repo is already cloned and you need to switch it to your personal key:

```bash
git remote set-url origin git@mygithub.com:username/repo.git

```

## 5. Automatic Commit Identity (Optional)

To ensure your work email doesn't leak into personal commits, you can automate identity switching based on the folder path.

1. **Modify Global Config:**
`nano ~/.gitconfig`
```ini
[user]
    name = Your Work Name
    email = work_email@company.com

[includeIf "gitdir:~/Documents/Personal/"]
    path = ~/.gitconfig-personal

```


2. **Create Personal Config:**
`nano ~/.gitconfig-personal`
```ini
[user]
    name = Your Personal Name
    email = personal_email@gmail.com

```



## 6. Verification Commands

To test if your Mac is correctly identifying you for both accounts:

* `ssh -T git@github.com` (Should show Work username)
* `ssh -T git@mygithub.com` (Should show Personal username)

---

**Is there anything else you'd like to add to this documentation, or are you all set?**