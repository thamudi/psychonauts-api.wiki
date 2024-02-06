![psychonauts-api](https://raw.githubusercontent.com/thamudi/psychonauts-api/main/public/images/psychonauts-logo.png) ![api](https://raw.githubusercontent.com/thamudi/psychonauts-api/main/public/images/api.png)

## Welcome to the psychonauts-api wiki!
An Api Tribute to the cult classic game Psychonauts

Now officially on [public-apis](https://github.com/public-apis/public-apis#games--comics) 🎉🎉 🍕

## Endpoints
You mainly have two endpoints

### `/api/powers`

This endpoint is used to fetch Psychonauts Psi-powers!

The endpoints support only two quires:

`limit` which is used to limit the number of powers

`name` regex query that returns to you a single result based on your search query parameters, meaning it cannot be used with the limit query.

Example:

#### Get all powers:
```
https://psychonauts-api.vercel.app/api/powers
```
#### Limit up to 2 powers:
```
https://psychonauts-api.vercel.app/api/powers?limit=2
```
#### Get pyrokinesis power
```
https://psychonauts-api.vercel.app/api/powers?name=pyro
```

### `/api/characters`

This endpoint is used to fetch Psychonauts characters.

The endpoints support only three quires:

`limit` which is used to limit the number of powers

`gender` which is used to fetch a list of characters based on their gender. **Note:** can be used with limit.

`name` regex query that returns to you a single result based on your search query parameters, meaning it cannot be used with the limit query.

Example:

#### Get all characters:
```
https://psychonauts-api.vercel.app/api/characters
```
#### Limit up to 2 characters:
```
https://psychonauts-api.vercel.app/api/characters?limit=5
```
#### Get characters who are female only:
**Note:** Only `female` and `male` are available for now.
```
https://psychonauts-api.vercel.app/api/characters?gender=female
```
#### Get up to 2 characters who are female only:
```
https://psychonauts-api.vercel.app/api/characters?limit=5&gender=female
```
#### Get the character Razputin: 
```
https://psychonauts-api.vercel.app/api/powers?name=raz
```