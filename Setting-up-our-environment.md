# Getting started
## Setup
Before we dive into Django, we are going to set up our development environment.

### Installing Python
We first need to make sure that we have Python 3 installed.
To verify that, run this in your terminal / command-line:
```bash
python --version     # verify that the output doesn't contain Python 2
```
or
```bash
python3 --version
```

If you didn't get a message saying _command not found_, then Python 3 is installed!

But if you did, you need to install it:
- For Windows users, [download it here](https://www.python.org/downloads/).
- For macOS users, please [refer here](https://wsvincent.com/install-python3-mac/).
- For Linux users, it's probably _already_ installed. In case not, run:
  - Ubuntu (and Debian-based distros): `sudo apt install python3`
  - Arch Linux: `sudo pacman -S python`
  - Fedora: `sudo dnf install python3`

You also need to verify that your PATH is set up correctly. The PATH is what tells your OS in which folders it should look for commands when you try to run one. Even if you correctly installed Python, you still might be getting an output printing _command not found_.

Normally, you won't get this type of problem on Linux nor on macOS. If you're on Windows and are sure that Python is installed and simply not being found, please [refer to here](https://geek-university.com/python/add-python-to-the-windows-path/).