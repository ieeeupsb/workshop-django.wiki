# Setup
Before we dive into Django, we are going to set up our development environment.

## Installing Python
We first need to make sure that we have Python 3 installed (versions above 3.4 are okay).

To verify this, run this in your terminal / command-line:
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

## Creating our virtual environment
When developing things in Python, you sometimes find that you need to install some third-party modules to work with. In Python you have `pip`, Python's own package manager, in the same way you have `apt` on Ubuntu and `npm` on Node.js.

`pip` made it easy to install Python modules, and Django is nothing more that a third-party module.
But because Python is installed in you OS, installing Django might not be ideal to install in our global Python, as we only need it in projects that include Django.

That's why we usually create a local copy of Python for each project we're working on, and that local copy is known by the term **virtual environment** (also known as virtualenv).

To be able to create Python virtual environments, you need to install the `virtualenv` module, by running
```bash
pip3 install virtualenv
```

Then, create the folder in where you'll want your source code to be. While inside that directory, run:
```bash
python3 -m virtualenv env
```
This command will create a folder called `env`, in which a local copy of Python will be created.

Now, we need to tell the OS to use that copy of Python instead of our globally installed one:
```bash
source env/bin/activate
```

If your prompt gained the prefix `(env)`, it means that we've successfully activated our virtualenv, and when we call `python` it defaults to the Python inside the `env/` directory.

To deactivate the virtualenv, you simply call `deactivate`. Don't call that just yet, as we'll be needing the virtual environment throughout the development.

## Installing Django

Now that we're inside our newly created virtual environment, we're going to install Django so that we can start developing our first app.

To install Django, you simply need to run:
```bash
pip install -U django     # -U means upgrade, if it exists
```

For this project, we're also going to need `Pillow`, a Python module that helps in manipulating image files:
```bash
pip install -U Pillow
```

In case you're wondering how to check installed packages, you can list them with the command:
```bash
pip freeze
```

Everything is ready to start working with Django!