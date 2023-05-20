## Flow
### Registration
This web application requires a unique registration code to sign up. The code is generated when an admin adds a user email to the lobby. This workflow prevents admins from being spammed with registration attempts on this closed platform. Once the admin adds the email to the lobby, they need to share the unique code with the user for registration completion.
### Password-reset email
Upon registration you'll get to choose a password. If you would forget that password, you still have the option to use the `forgot password?` feature. This will send an e-mail with a password change link. If the e-mail client can't handle the HTML formatting, you should still be able to copy the link.

The forgot password email is sent from the account specified in the environmental variables (`SECRET_EMAIL_USER` and `SECRET_EMAIL_USER_PSWD`) that you can specify in the `.env` file in the main folder. If you're using Gmail, you may need to generate an [app password](https://support.google.com/mail/answer/185833?hl=en-GB). Please note that other mail clients might have different requirements.
## Technology
To make authentication possible we use the [`dj-rest-auth`](https://dj-rest-auth.readthedocs.io/en/latest/) library. We use [JSON Web Tokens](https://jwt.io/) within HTTPOnly cookies. We use a strict same-site policy and rotate and blacklist our tokens. We use a default interval of 5 minutes for access tokens to become invalid and 14 days for the refresh token to become invalid. This implies a user only needs to login again after more than 14 days of inactivity.