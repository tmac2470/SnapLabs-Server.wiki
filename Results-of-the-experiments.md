## Get results of the given user

| /results/user/:userId | GET |
|---|---|

The _id field represent the id of the specific results which can be used in *Get One Result of the given ResultId* 

## Store a result to a specific user

| /results/user/:userId | POST |
|---|---|

    HTTP Message Body
    {
      "experimentId": <string>,
      "data": <string>,
      "userId": <string>
    }

*Require auth JWT header

## Get a result through the given ResultId
The :id can be achieved from *Get results of the given user*

| /results/:id | Get |
|---|---|

## Delete One Result based on Given ResultId

| /results/:id | Delete |
|---|---|

*Require auth JWT header




