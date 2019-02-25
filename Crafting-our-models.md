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
- A `User` should have his/her own **profile picture**.

For the **`Publication`**, this can be defined as:
- An image or video, that is the **content** of the `Publication`.
- A `User` that is **owner** of that `Publication`.
- A **caption**, that might be empty.
- A **date** and **time** that `Publication` was made.

For the **`Comment`**, this can be defined as:
- A text that represents the **content** of that `Comment`.
- A `User` that is **owner** of that `Comment`.
- A **date** and **time** that `Comment` was posted.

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

