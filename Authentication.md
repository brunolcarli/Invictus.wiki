For some service features, like writing operations (through GraphQL mutations) it is required to authenticate on the service, due to restrictions on the mutations to avoid dirtying the database with fake, invalid or repeated data insertion, and also reducing the probability os spam insertions.

## The authentication method

The authentication method is a [JWT](https://jwt.io/) based authentication. A registered user may send a login request to the service, if login succeeds the API will return a `token` which grants the session usage of the service. This token must be sent inside the `Authentication` *headers* on protected requests as *Bearer*:


```js
headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer bsyuAUIyuABYUAiuADS.IUAiuISUBDIUYIUASIUASIUS.ISAGUYGUYSAd-sbauydGISUAGDsIUABsa'
  },
```

## The user creation

The user must be created on the backend, there is not a way to create a member from outside the API. If you are running and hosting a personal Invictus server, you may create a user from django shell, there is a shortcut on *Makefile* to call the shell based on your `ENV_REF`.

Supposing you are running a local **development service**:

path: invictus root


```bash
$ # Export environment reference (development for this example)
$ export ENV_REF=development
$ # Invoke django shell
$ make shell
```

Once the django shell is returned to you:

```py
>>> # import User model
>>> from django.contrib.auth.models import User
>>> # Create a new user
>>> user = User.objects.create(username='Foo')
>>> # set user password
>>> user.set_password('baz')
>>> # Save the user object
>>> user.save()
```

The created user may now request to login on the service

