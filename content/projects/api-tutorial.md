---
title: "Sports Card API Tutorial"
date: 2026-12-09
description: "How to use my Sports Card API with Laravel"
draft: false
---

## About My Project

My API stores information about sports cards and players. It allows users to create, view, update, and delete records.

In Project 1, I used PHP and PDO to connect to MySQL. In Project 2, I use Laravel and Eloquent. I also use Sanctum for bearer token authentication.

## Changes from Project 1

| Project 1 | Project 2 |
|---|---|
| PHP and PDO | Laravel and Eloquent |
| Fixed bearer token | Laravel Sanctum |
| Manual database setup | Migrations and seeders |
| Local NGINX setup | Docker Compose |

## Database Tables

The players table stores:

- id
- name
- sport
- team

The cards table stores:

- id
- player_id
- brand
- year
- card_number
- card_condition

Each card has a player_id that identifies its player. A player can have multiple cards.

## API Address

The API runs at:

http://localhost:8000

All API routes begin with /api.

## Endpoints

| Method | Endpoint | Authentication |
|---|---|---|
| GET | /api/players | None |
| GET | /api/players/{id} | None |
| POST | /api/players | None |
| PUT | /api/players/{id} | None |
| DELETE | /api/players/{id} | Bearer token |
| GET | /api/cards | None |
| GET | /api/cards/{id} | None |
| POST | /api/cards | None |
| PUT | /api/cards/{id} | None |
| DELETE | /api/cards/{id} | Bearer token |
| POST | /api/login | None |
| GET | /api/me | Bearer token |
| POST | /api/logout | Bearer token |

## GET /api/players

This request returns all players.

```bash
curl -H "Accept: application/json" \
  http://localhost:8000/api/players
```

Example response (200):

```json
{
  "success": true,
  "message": "Players retrieved successfully",
  "data": [
    {
      "id": 1,
      "name": "Michael Jordan",
      "sport": "Basketball",
      "team": "Chicago Bulls"
    }
  ],
  "total": 1
}
```

## POST /api/players

This request creates a new player.

```bash
curl -X POST http://localhost:8000/api/players \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"name":"Test Player","sport":"Basketball","team":"Test Team"}'
```

Example response (201):

```json
{
  "success": true,
  "message": "Player created successfully",
  "data": {
    "id": 2,
    "name": "Test Player",
    "sport": "Basketball",
    "team": "Test Team"
  }
}
```

Use the ID returned by the API for the following requests. Replace PLAYER_ID with that ID.

## GET /api/players/{id}

This request returns one player.

```bash
curl -H "Accept: application/json" \
  http://localhost:8000/api/players/PLAYER_ID
```

Example response (200):

```json
{
  "success": true,
  "message": "Player retrieved successfully",
  "data": {
    "id": 2,
    "name": "Test Player",
    "sport": "Basketball",
    "team": "Test Team"
  }
}
```

## PUT /api/players/{id}

This request updates a player's team.

```bash
curl -X PUT http://localhost:8000/api/players/PLAYER_ID \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"team":"Updated Team"}'
```

Example response (200):

```json
{
  "success": true,
  "message": "Player updated successfully",
  "data": {
    "id": 2,
    "name": "Test Player",
    "sport": "Basketball",
    "team": "Updated Team"
  }
}
```

## GET /api/cards

This request returns all cards.

```bash
curl -H "Accept: application/json" \
  http://localhost:8000/api/cards
```

Example response (200):

```json
{
  "success": true,
  "message": "Cards retrieved successfully",
  "data": [
    {
      "id": 1,
      "player_id": 1,
      "brand": "Topps",
      "year": 1998,
      "card_number": "SB6",
      "card_condition": "Good"
    }
  ],
  "total": 1
}
```

## POST /api/cards

This request creates a new card. Replace PLAYER_ID with the ID of the test player.

```bash
curl -X POST http://localhost:8000/api/cards \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"player_id":PLAYER_ID,"brand":"Topps","year":2020,"card_number":"T1","card_condition":"Good"}'
```

Example response (201):

```json
{
  "success": true,
  "message": "Card created successfully",
  "data": {
    "id": 2,
    "player_id": 2,
    "brand": "Topps",
    "year": 2020,
    "card_number": "T1",
    "card_condition": "Good"
  }
}
```

Replace CARD_ID in the following requests with the ID returned by the API.

## GET /api/cards/{id}

This request returns one card.

```bash
curl -H "Accept: application/json" \
  http://localhost:8000/api/cards/CARD_ID
```

Example response (200):

```json
{
  "success": true,
  "message": "Card retrieved successfully",
  "data": {
    "id": 2,
    "player_id": 2,
    "brand": "Topps",
    "year": 2020,
    "card_number": "T1",
    "card_condition": "Good"
  }
}
```

## PUT /api/cards/{id}

This request changes the condition of a card.

```bash
curl -X PUT http://localhost:8000/api/cards/CARD_ID \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"card_condition":"Excellent"}'
```

Example response (200):

```json
{
  "success": true,
  "message": "Card updated successfully",
  "data": {
    "id": 2,
    "player_id": 2,
    "brand": "Topps",
    "year": 2020,
    "card_number": "T1",
    "card_condition": "Excellent"
  }
}
```

## POST /api/login

Unlike Project 1, the API does not use a fixed bearer token. Laravel Sanctum creates a token after a successful login.

```bash
curl -X POST http://localhost:8000/api/login \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"email":"student@university.edu","password":"student123"}'
```

Example response (200):

```json
{
  "message": "Login successful",
  "token": "1|example-token",
  "token_type": "Bearer",
  "expires_in": 3600,
  "user": "Student"
}
```

The token and user name shown here are examples. Copy the actual token returned by login.

```bash
TOKEN='paste-your-token-here'
```

The token expires after one hour.

## GET /api/me

This protected endpoint returns information about the logged-in user.

```bash
curl -H "Accept: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  http://localhost:8000/api/me
```

Example response (200), showing the main user fields:

```json
{
  "user": {
    "id": 1,
    "name": "Student",
    "email": "student@university.edu"
  }
}
```

The response may also include account timestamps.

## DELETE /api/cards/{id}

This request deletes the test card. A valid bearer token is required.

```bash
curl -X DELETE http://localhost:8000/api/cards/CARD_ID \
  -H "Accept: application/json" \
  -H "Authorization: Bearer $TOKEN"
```

Example response (200):

```json
{
  "success": true,
  "message": "Card deleted successfully"
}
```

## DELETE /api/players/{id}

This request deletes the test player. Its cards must be deleted first.

```bash
curl -X DELETE http://localhost:8000/api/players/PLAYER_ID \
  -H "Accept: application/json" \
  -H "Authorization: Bearer $TOKEN"
```

Example response (200):

```json
{
  "success": true,
  "message": "Player deleted successfully"
}
```

## POST /api/logout

This request deletes the token used by the current request.

```bash
curl -X POST http://localhost:8000/api/logout \
  -H "Accept: application/json" \
  -H "Authorization: Bearer $TOKEN"
```

Example response (200):

```json
{
  "message": "Logged out"
}
```

The token can no longer be used after logout.

## Input Validation

- Required text fields cannot be blank.
- Text fields have maximum lengths.
- A card must reference an existing player.
- Card years must be integers from 1800 through next year.
- A player cannot be deleted while they still have cards.
- PUT requests can update individual fields.

## Status Codes

| Status | Meaning |
|---|---|
| 200 | Request successful |
| 201 | Record created |
| 401 | Missing or invalid token or incorrect login |
| 404 | Record not found |
| 405 | Method not allowed |
| 409 | Player still has cards |
| 422 | Invalid input |

## Testing

Run the cURL tests from the code folder:

```bash
bash test_curl.sh
```

The HTML test client is available at:

http://localhost:8000/test_client.html

Both test clients finished with 28 passed and 0 failed.

## Course References

- [Module 2 Laravel Examples](https://github.com/nkuase/ase230/tree/main/module2/code/1_Laravel)
- [Module 3 Docker Examples](https://github.com/nkuase/ase230/tree/main/module3/code/1_Docker)

I used the course examples to rebuild my Project 1 Sports Card API with Laravel.

See the [Docker Deployment Guide](/projects/docker-deployment/) for setup instructions.
