## Home

Welcome to the official wiki for the `CoconutLorikeet/bin` repository\! This repository houses a collection of personal utility scripts designed to streamline various tasks.

The goal of this wiki is to provide detailed information on each script, including its purpose, how to use it, and any prerequisites. Whether you're looking to understand what a specific script does or how to contribute, you'll find the information here.

-----

## Getting Started

### Cloning the Repository

To get started with these scripts, you'll first need to clone the repository to your local machine.

```bash
git clone https://github.com/CoconutLorikeet/bin.git
cd bin
```

### Adding to Your PATH (Optional, but Recommended)

For easier access to your scripts from any directory in your terminal, you might want to add the `bin` directory to your system's `PATH` environment variable.

**For Bash/Zsh users:**

Edit your `~/.bashrc` or `~/.zshrc` file:

```bash
echo 'export PATH="/path/to/your/bin:$PATH"' >> ~/.bashrc # or ~/.zshrc
source ~/.bashrc # or source ~/.zshrc
```

**Remember to replace `/path/to/your/bin` with the actual path to where you cloned the `bin` repository.**

-----

## **📚 Script Reference & Examples**

Here's a detailed breakdown of each script with practical examples:

### **🔐 export-gpg.sh**

Exports your GPG public and private keys to a specified file. This is crucial for backing up your keys or transferring them to a new machine.
**Usage:**
export-gpg.sh

Example:
To export the GPG key with ID 0xYOURKEYID to a file named my\_gpg\_keys.asc in your home directory:
export-gpg.sh 0xYOURKEYID \~/my\_gpg\_keys.asc

*You will be prompted for your GPG passphrase to export the private key.*

### **📝 list-gpg.sh**

Lists all GPG keys (public and private) currently available on your system. Useful for quickly identifying key IDs and their details.
**Usage:**
list-gpg.sh

**Example:**
list-gpg.sh

**Expected Output (example):**
/home/user/.gnupg/pubring.kbx
\-----------------------------
pub   rsa3072 2023-01-15 \[SC\]
      YOURKEYIDHERE
uid           \[ultimate\] John Doe \<john.doe@example.com\>
sub   rsa3072 2023-01-15 \[E\]

### **✨ generate-gpg.sh**

Guides you through the process of generating a new GPG key pair. This script simplifies the gpg \--full-generate-key command with common recommendations.
**Usage:**
generate-gpg.sh

**Example:**
generate-gpg.sh

*The script will prompt you for details like key type, key size, expiration date, your name, email, and a passphrase.*

### **🍃 start\_mongodb.sh**

A simple script to start your MongoDB daemon. Assumes a default data directory or allows specifying one.

**Notes** Save your `MONGODB_DB_PATH` & `MONGODB_LOG_PATH` inside `.bash_profile`.

**Usage:**
start\_mongodb.sh

Example 1 (Default Data Directory):
If your MongoDB data directory is at /data/db (common default):
start\_mongodb.sh

*You might need appropriate permissions to write to the data directory.*

### **🔑 generate-ssh**

Generates a new SSH key pair (public and private keys) and saves them to the standard \~/.ssh directory. It uses ssh-keygen with common secure defaults.
**Usage:**
generate-ssh

**Example 1 (Default Name id\_rsa):**
generate-ssh

*This will generate \~/.ssh/id\_rsa and \~/.ssh/id\_rsa.pub. You will be prompted for a passphrase.*

### **✍️ tell-git-about-gpg-signing-key.sh**

Configures your Git global settings to use a specific GPG key for signing commits. This adds an extra layer of trust and verification to your Git history.
**Usage:**
tell-git-about-gpg-signing-key.sh

Example:
To configure Git to use the GPG key with ID 0xYOURKEYID for signing commits:
tell-git-about-gpg-signing-key.sh

*After running this, all your future Git commits will be signed by default. You can verify this with git config \--global user.signingkey.*
-----

## Contributing

We welcome contributions to the `CoconutLorikeet/bin` repository\! If you have a useful script you'd like to add or an improvement to an existing one, please follow these guidelines:

1.  **Fork the repository.**
2.  **Create a new branch** for your feature or bug fix: `git checkout -b feature/your-feature-name`
3.  **Add your script(s)** to the `bin` directory.
4.  **Document your script(s)** by adding a new section to the `Detailed Script Documentation` on this wiki.
5.  **Submit a Pull Request** with a clear description of your changes.

-----

## License

This project is licensed under the [MIT License](LICENSE.md).

-----

### How to Implement This Wiki on GitHub:

1.  **Go to your repository:** `https://github.com/CoconutLorikeet/bin`
2.  **Click on the "Wiki" tab.** If it's your first time, you'll see a button to "Create the first page."
3.  **Name the first page `Home`** (this is usually the default, but double-check).
4.  **Copy and paste the content above into the wiki editor.**
5.  **Save the page.**
6.  **Create new pages** for `Getting Started`, `Scripts Overview`, `Detailed Script Documentation`, `Contributing`, and `License` by clicking "New Page" on the wiki sidebar and copying the relevant sections.
7.  **Link between pages:** GitHub's wiki uses standard Markdown links. For example, to link to the "Getting Started" page, you'd use `[[Getting Started]]`. I've used this for the "Scripts Overview" section.

This detailed wiki structure should provide a solid foundation for documenting your useful scripts\! Let me know if you'd like to expand on any specific section.