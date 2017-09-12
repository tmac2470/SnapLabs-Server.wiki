## Sign in
Send an email and password pair to sign in. When the pair is valid, JWT is return for subsequent authentications.

| /auth/signin | POST |
|---|---|

    HTTP Message Body
    {
      "email": <string>,
      "password": <string>
    }

## Sign up
Send an email and password pair to sign up in json format. When the email is not duplicated, the process succeed.

| /auth/signup | POST |
|---|---|

    HTTP Message Body
    {
      "email": <string>,
      "password": <string>
    }

## Forget password
Send an email address in body to make server send a temporary reset token to the related user

| /auth/forget | POST |
|---|---|


    HTTP Message Body
    {
      "email": <string>
    }

## Reset password
Send token got from forget password api plus new password to server to reset the password.

| /auth/reset | POST |
|---|---|

    HTTP Message Body
    {
      "token": <string>,
      "password": <string>
    }




