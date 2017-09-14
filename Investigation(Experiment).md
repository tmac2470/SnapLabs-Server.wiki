## Get all experiments
Get experiments belonged to all users

| /experiments/ | GET |
|---|---|

    query parameter: 
         afterDate: date(YYYY-MM-DD)
         beforeDate: date(YYYY-MM-DD)
         sort: lastUpdated, -lastUpdated, author, -author, -createdate, createdate
         query:
         fields: title, description,serial-number, all
         page: number
         perPage: number

For Example:

    /experiments?after=2017-07-25&before=2017-09-14&query=&fields=all&sort=-lastupdated
**Default** afterDate is 20 days before today, default beforeDate is today.

**Default** sort is -lastUpdated

**Default** page is 1

**Default** perPage is 20


## Add a new experiment to a specific user
Add a new experiment to given user with id

| /experiments/user/:userId | POST |
|---|---|

*Require auth JWT header

## Get experiments of a specific user
list experiments according to given user with id

| /experiments/user/:userId | GET |
|---|---|

*Require auth JWT header

## Get a specific experiment
Get experiment according to experiment id listed in Get all experiment endpoint

| /experiments/:id | GET |
|---|---|

## Update a specific experiment
update experiment according to experiment id

| /experiments/:id | PUT |
|---|---|

*Require auth JWT header

## Delete a specific experiment
update experiment according to experiment id

| /experiments/:id | DELETE |
|---|---|

*Require auth JWT header





