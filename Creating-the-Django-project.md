## Creating the Django project

Now that we have everything ready, we're going to create our Django project.

While inside our [previously created virtual environment](https://github.com/ieeeupsb/workshop-django/wiki/Setting-up-our-environment), and inside the directory in which we want our project to be, we're going to run:
```bash
django-admin startproject not_instagram
```

You'll notice a new folder `not_instagram/` that was created, which holds a newly created Django project!

Inside it, you'll find the following structure:
```
not_instagram/              # root of our project
├── manage.py               # our management tool, to manage our project
└── not_instagram           # the main Django app (more on apps later)
    ├── __init__.py
    ├── settings.py         # our project's configurations
    ├── urls.py             # the urls defined in our project
    └── wsgi.py             # utility to run our project in servers

```

It may not seem like much, but that's exactly the point! Django was designed to be little from the beginning so that you can build small to huge sized projects with it.

Also, Django was built to be a modular web framework, since it's whole structure and logic is built on top of "apps".

Right now, we only have the main app that was created with the project, which is the directory `not_instagram` (the one inside `not_instagram`).
You could go and build your whole website inside this app, but you'll be missing out on the advantages that Django gives you, as a modular framework.

When developing Django projects, I prefer to leave all the core functionality (database models) inside its own app, and the rest of the website (frontend and necessary logic of it) on a separate app.

This makes it extremely easy to maintain and upgrade a website, as everything isn't coupled into a big chunk of code. Making a new version of your website is as easy as creating a new Django app and developing it there, as all your models never were glued up to your old website.