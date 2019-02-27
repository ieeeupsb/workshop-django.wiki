So now that [we've created our project and generated our core app](https://github.com/ieeeupsb/workshop-django/wiki/Getting-started-with-Django), we need to create our first models.

**If you've worked with databases before**, a model can be seen as a table in your database. You would normally define the database schema, with its fields and the respective types.

**If you've never worked with databases before**, a model is an entity of your system. Stuff like a `User`, `Post`, `Comment`, `Message`, for example, can all be considered a model in our project. Each model can also have its own properties. So, for example, a User could have properties like `first_name`, `last_name`, `email`, `password`.

For the context of this workshop, as we're doing our own imitation of Instagram, we should define the following models:
- `User` - a normal user, that uses the website
- `Post` - a photo/video that was published to the website
- `Comment` - a comment, posted by a `User` on a `Post`

## Organizing what we need
Now that we know what models we are going to create, we need to define which properties each model should have.
To do this, we just need to think about the information each model should hold.

For the **`User`**, this can be defined as:
- Having a **username**, **email**, **first name**, **last name**, **password** and **date of birth**.
- A `User` should have his/her own **bio**.
- A `User` should have his/her own **profile picture**.

For the **`Publication`**, this can be defined as:
- An image or video, that is the **content** of the `Publication`.
- A `User` that is **owner** of that `Publication`.
- A **caption**, that might be empty.
- A **date** and **time** that `Publication` was made.

For the **`Comment`**, this can be defined as:
- A text that represents the **content** of that `Comment`.
- A `User` that is **owner** of that `Comment`.
- A `Publication`, that represents **where** that `Comment` was made.
- A **date** and **time** that `Comment` was created.

If you've worked with databases before, you're probably seeing the schema already. If you're not, don't worry: everything's going to be crystal clear in a second.

## Defining our models

After organizing everything about the data we are going to hold on our database, we can continue and start writing the code for our models.

As we already know, the models are going to be defined in the file `models.py`, that's inside the `core` app.
```bash
not_instagram/
├── core
│   ├── models.py        # <--- THIS file
│   ├── ...
├── ...
```

To create a Django model, it's as simple as defining a Python class, that inherits `django.db.models.Model`.
Let's start creating our `Publication` model, as a first example:
```python
from django.db import models

class Publication(models.Model):
    pass
```

Great! Now we just need to define its respective attributes. 

In the case of the Publication, as we've organized above, we are going to define the following fields: `content`, `owner`, `caption`, `date` and `time`.

Using the [available fields in Django](https://docs.djangoproject.com/en/2.1/ref/models/fields/), we're going to define the required fields for this model:

```python
from django.db import models

class Publication(models.Model):
    content = models.ImageField(upload_to='photos/')
    # owner
    caption = models.CharField(max_length=100)
    published_at = models.DateTimeField(auto_now_add=True)
```

Let me explain what happened in here:

- We defined the **`content`** field, as an [`ImageField`](https://docs.djangoproject.com/en/2.1/ref/models/fields/#imagefield). This type of field is able to hold an image as it's value, so that you can display the image in the frontend side of the website. The argument `upload_to` specifies in which directory new images will be stored, after creating an object of this model. If you like knowing what's happening under the hood: in the database, this field only stores the path to an image. This field is the reason why we needed to install the Python module `Pillow`.
- We defined the **`caption`** field, as a [`CharField`](https://docs.djangoproject.com/en/2.1/ref/models/fields/#charfield) type. This is the default field type for text, and **has one required argument**: `max_length`. We have set its value to 100 as it is enough characters for a publication caption.
If you've worked with databases before, this is the equivalent of the typical `varchar` field, that also requires a `max_length` argument.
- We defined the **`published_at`** field. As we want to hold both date and time, we can use a single [`DateTimeField`](https://docs.djangoproject.com/en/2.1/ref/models/fields/#datetimefield), instead of 2 fields consisting of date and time, respectively. The argument **`auto_now_add`** being set to `True`, means that, by default, this field will be **automatically populated** with the current date and time, at the time of its creation.

We left the **`owner`** field alone for now, as we don't have a `User` model yet.

Next, in the same way we defined the `Publication` model, let's create the `Comment` model:
```python
from django.db import models

class Publication(models.Model):
    content = models.ImageField(upload_to='photos/')
    # owner
    caption = models.CharField(max_length=100)
    published_at = models.DateTimeField(auto_now_add=True)

class Comment(models.Model):
    content = models.CharField(max_length=500)
    # owner
    publication = models.ForeignKey(Publication, on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)
```
As we can see here, we have a new type of field in this model. The **`publication`** field, that will hold information about which `Publication` the `Comment` belongs to, is a field of type [`ForeignKey`](https://docs.djangoproject.com/en/2.1/ref/models/fields/#foreignkey).

Basically, what this is saying, is that the field **`publication`** of the `Comment` model **will be an object of the model `Publication`**. This field also specifies an **`on_delete`** argument, that tells Django what to do whenever this field is deleted.
As we have set it to `models.CASCADE`, this means that if the `Publication` that is in this field is deleted, the `Comment` that references it is also deleted.
You can learn more about which options there exist for `on_delete` [in the official documentation](https://docs.djangoproject.com/en/2.1/ref/models/fields/#django.db.models.ForeignKey.on_delete).

Right now, we're only missing the `User` model. As our requirements for this model are fairly simple, we can use Django's [own implementation of the `User` model](https://docs.djangoproject.com/en/2.1/topics/auth/default/#user-objects). This model specifies everything we decided above (`username`, `email`, `first name`, `last name`, `password` and `date of birth`), except our required `bio` and `profile_picture`.

Before adding the additional fields to Django's `User` model, let's add the `User` to the `Publication` and `Comment`, as the **`owner`** field:
```python
from django.db import models
from django.contrib.auth.models import User

class Publication(models.Model):
    content = models.ImageField(upload_to='photos/')
    owner = models.ForeignKey(User, on_delete=models.CASCADE)
    caption = models.CharField(max_length=100)
    published_at = models.DateTimeField(auto_now_add=True)

class Comment(models.Model):
    content = models.CharField(max_length=500)
    owner = models.ForeignKey(User, on_delete=models.CASCADE)
    publication = models.ForeignKey(Publication, on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)
```

## Adding functionality to the default `User`

Now we are going to add our additional fields to the `User` model, but instead of adding them directly to that model, we are going to create a **proxy model**. A proxy model is just another class that provides a different interface for the same underlying database model. So, we are going to have an aditional model to hold the extras of the `User`, and instead of accessing them directly, say, with `user.bio`, we are going to have `user.profile.bio`.

With this in mind, we define the `Profile` model:
```python
from django.db import models
from django.contrib.auth.models import User

class Profile(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    bio = models.CharField(max_length=50)
    picture = models.ImageField(upload_to='profile/')

class Publication(models.Model):
    content = models.ImageField(upload_to='photos/')
    owner = models.ForeignKey(User, on_delete=models.CASCADE)
    caption = models.CharField(max_length=100)
    published_at = models.DateTimeField(auto_now_add=True)

class Comment(models.Model):
    content = models.CharField(max_length=500)
    owner = models.ForeignKey(User, on_delete=models.CASCADE)
    publication = models.ForeignKey(Publication, on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)
```

So now the functionality is well separated! The `User` model will hold the user's main information, and the `Profile` model will hold our extra fields. Each `User` has a **unique** `Profile` **associated** and vice-versa, as the connection between the two models is secured by the use of a [OneToOneField](https://docs.djangoproject.com/en/2.1/ref/models/fields/#onetoonefield).

Although the conditions for uniqueness between users and their profiles is set, we still need to make sure that, whenever a `User` is created, a respective `Profile` for that `User` is created too.

We can do this by **setting up signals**. Signals are the database equivalent of triggers, but directly in Django. We can define functionality to happen before or after a creation of a new model instance, and that is exactly what we are going to do.

After the creation of a `User`, we are going to tell Django to also create a respective `Profile`:
```python
from django.db import models
from django.contrib.auth.models import User
from django.dispatch import receiver
from django.db.models.signals import post_save

class Profile(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    bio = models.CharField(max_length=50)
    picture = models.ImageField(upload_to='profile/')

class Publication(models.Model):
    content = models.ImageField(upload_to='photos/')
    owner = models.ForeignKey(User, on_delete=models.CASCADE)
    caption = models.CharField(max_length=100)
    published_at = models.DateTimeField(auto_now_add=True)

class Comment(models.Model):
    content = models.CharField(max_length=500)
    owner = models.ForeignKey(User, on_delete=models.CASCADE)
    publication = models.ForeignKey(Publication, on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)

@receiver(post_save, sender=User)
def create_user_profile(sender, instance, created, **kwargs):
    if created:
        Profile.objects.create(user=instance)
```

## Final restrictions

Everything seems to be ready on the model side, but we're forgetting some restrictions that weren't so clear at first sight.

Right now, every field from every model is required a value. Everytime a `User` is created, for example, its `Profile` already needs to be given a `bio` and a `picture`, and the same happens for the `Publication`. Are we really required to fill a `caption` in our `Publication` everytime we want to post a new picture?
We need to add in some simple restrictions, that might make the platform a little more easy to use and less of a pain.

To do so, we need to learn 3 arguments every field has:
- `null`: if the field is allowed to be null, in the database. **the default is `False`**
- `blank`: if the field is allowed to be blank, when filling up forms (more on forms later). **the default is `False`**
- `default`: the default value for that field, if none given.

Knowing this, we can update our models to be a little more forgiving:
```python3
from django.db import models
from django.contrib.auth.models import User
from django.dispatch import receiver
from django.db.models.signals import post_save

class Profile(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    bio = models.CharField(max_length=50, default=None, null=True)
    picture = models.ImageField(upload_to='profile/', default=None, null=True)

class Publication(models.Model):
    content = models.ImageField(upload_to='photos/')
    owner = models.ForeignKey(User, on_delete=models.CASCADE)
    caption = models.CharField(max_length=100, null=True, blank=True)
    published_at = models.DateTimeField(auto_now_add=True)

class Comment(models.Model):
    content = models.CharField(max_length=500)
    owner = models.ForeignKey(User, on_delete=models.CASCADE)
    publication = models.ForeignKey(Publication, on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)

@receiver(post_save, sender=User)
def create_user_profile(sender, instance, created, **kwargs):
    if created:
        Profile.objects.create(user=instance)
```

Alright! We have all of our models defined.
We can now move on to our migrations.