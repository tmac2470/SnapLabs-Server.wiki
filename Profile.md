## Update user name

| /profiles/:id | POST |
|---|---|

    HTTP Message Body
    {
      "name": <string>
    }
:id is the _id string stored in JWT

*Require auth JWT header


## Update password

| /profiles/:id/password | POST |
|---|---|

    HTTP Message Body
    {
      "cPassword": <string>,
      "nPassword": <string>
    }

:id is the _id string stored in JWT

*Require auth JWT header