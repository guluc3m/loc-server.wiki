# Configuration values

The following are configuration values that can be introduced in the application. Ideally, production settings should be stored in `instance/production.conf`


## Secrets

The application needs a secret key to use for encryption of information. This key is set in the `SECRET_KEY` setting, and should be **random**.


## Database

SQLAlchemy is used to connect to the database.

### `SQLALCHEMY_DATABASE_URI`

String used to connect to the database


## Asynchronous tasks

[Celery](http://www.celeryproject.org/) is used to perform actions in an asynchronous way.

### `CELERY_BROKER_URL`

**Default value**: `'redis://localhost:6379'`

The URL of the broker to use in Celery.

### `CELERY_BACKEND`

**Default value**: `'redis://localhost:6379'`

The backend to use for results.


## Mailing

The server may send mails for actions such as restoring a password.

### `MAIL_SERVER`

Address of the server to use (e.g. `'smtp.gmail.com'`).


### `MAIL_PORT`

Server port to use (e.g. `465`).

### `MAIL_USE_SSL`

Whether to use SSL (should be `True`).

### `MAIL_DEFAULT_SENDER`

Default sender for all the emails.

### `MAIL_USERNAME`

Email address to use when logging in to the mail server.

### `MAIL_PASSWORD`

Password to use for login.


## JWT

JWT is used to manage sessions and a token must be sent as a parameter to every authenticated endpoint.

### `JWT_ALGORITHM`
**Default value**: `'HS512'`

From [pyJWT](http://pyjwt.readthedocs.io/), determines the cryptographic algorithm to use for JWT tokens. Possible values can be found in <http://pyjwt.readthedocs.io/en/latest/algorithms.html>


## Pagination

Several endpoints can return data in a paginated way in order to prevent collapsing client and server. These settings control how many items are returned per page

### `MATCHES_PER_PAGE`

**Default value**: `20`

Number of matches per page to return when accessing a paginated endpoint.

### `PARTIES_PER_PAGE`

**Default value**: `30`

Number of parties per page to return when accessing a paginated endpoint.

### `USERS_PER_PAGE`

**Default value**: `50`

Number of users per page to return when accessing a paginated endpoint.


## Web client pairing

These settings are used to interact with the frontend web application.

### `CLIENT_ROOT`

**Default value**: `'localhost'`

URL of the frontend web application.

### `CLIENT_FORGOT_PASSWORD_URL`

**Default value**: `'localhost/%(token)s'`

Where the user should be directed in the frontend web application to reset their password. This should be in the format: `url.com/%(token)s` to allow adding the token to the URL when sending the reset email.