# IsyaratKu API Documentation

This Wiki page provides detailed information about the IsyaratKu API Documentation. It includes descriptions of the available services and endpoints. Each endpoint is carefully explained to make integration easy. You will find request and response examples to help you through the implementation process. Use this guide to understand how to interact with the IsyaratKu API.

## Auth Service
The Authentication Service handles helps users sign up, log in, log out, reset passwords, and manage their profiles. It keeps everything secure and allows users to verify their email, change their username and email, and update their profile photo.

### Register
Used for regists a new user with email, password, and username.

* Endpoint: `/auth/register`
* Method: `POST`
* Request Body: 
```js
{
    "email": "user@example.com",
    "password": "password123",
    "username": "username"
}
```
* Response: 
    - **201 Created**: Verification email sent! User created Succesfully!
      ```
      {
          "message": "Verification email sent! User created successfully!"
      }
      ```
    - **422 Unprocessable Entity**: Email and/or Password is required.
      ```
      {
          "email": "Email is required",
          "password": "Password is required"
      }
      ```
    - **500 Internal Server Error**: An error occurred while registering user.
      ```
      {
          "message": "An error occurred while registering user"
      }
      ```

### Login
Used for logs in a user with the email and password.

* Endpoint: `/auth/login`
* Method: `POST`
* Request Body:
```js
{
    "email": "user@example.com",
    "password": "password123",
}
```
* Response
    - **200 OK**: User logged in Succesfully, returns user token and information.
      ```
      {
          {
          "message": "User logged in successfully",
          "token": "...",
          "user": {
              "uid": "...",
              "email": "...",
              "emailVerified": true,
              "isAnonymous": false
                  }
           }
      }
      ```
    - **422 Unprocessable Entity**: Email and/or Password is required.

      ```
      {
          "email": "Email is required",
          "password": "Password is required"
      }
      ```

    - **500 Internal Server Error**: An error occurred while logging in.
      ```
      {
          "message": "An error occurred while logging in"
      }
      ```

### Logout
Used for logs out the currently logged-in user.

* Endpoint: `/auth/logout`
* Method: `POST`
* Request Header:
```js
{
    `Authorization: Bearer <token>`
}
```
* Response:
    - **200 OK**: User logged in Succesfully, returns user token and information.
      ```
      {
          "message": "User logged out successfully"
      }
      ```
    - **401 Unauthorized**: No user logged in.

      ```
      {
          "error": "No user logged in"
      }
      ```

    - **500 Internal Server Error**: An error occurred while logging out.
      ```
      {
          "error": "An error occurred while logging out"
      }
      ```

### Forgot Password
Used for sends a password reset email to the provided email address.

* Endpoint: `/auth/forgot-password`
* Method: `POST`
* Request Body:
```js
{
    "email": "user@example.com"
}
```
* Response:
    - **200 OK**: Password reset email sent successfully!.
      ```
      {
          "message": "Password reset email sent successfully!"
      }
      ```
    - **422 Unprocessable Entity**: Email is required.

      ```
      {
          "email": "Email is required"
      }
      ```

    - **500 Internal Server Error**: An error occurred while logging out.
      ```
      {
          "error": "An error occurred while sending password reset email"
      }
      ```

### Get User Info
Used for retrieves information about the currently logged-in user.

* Endpoint: `/auth/user-info`
* Method: `GET`
* Request Body:
```js
{
    `Authorization: Bearer <token>`
}
```
* Response:
    - **200 OK**: Returns user information.
      ```
      {
          "user": {
            "createdAt": {
               "_seconds": ...,
               "_nanoseconds": ...
            },
          "username": "...",
          "email": "...",
          "url_photo": "https://storage.googleapis.com/...jpeg",
          "asl_score": ...,
          "bisindo_score": ...
         }
      }
      ```
    - **401 Unauthorized**: No user logged in.

      ```
      {
          "error": "No user logged in"
      }
      ```
    - **404 Not Found**: User not found.

      ```
      {
          "error": "User not found"
      }
      ```
    - **500 Internal Server Error**: An error occurred while retrieving user information.
      ```
      {
          "error": " An error occurred while retrieving user information"
      }
      ```

### Change Username
Used for changes the username of the currently logged-in user.

* Endpoint: `/auth/change-username`
* Method: `PUT`
* Request Body:
```js
{
    "oldUsername": "...",
    "newUsername": "..."
}
```
* Response:
    - **200 OK**: Username updated successfully.
      ```
      {
          "message": "Username updated successfully"
      }
      ```
    - **400 Bad Request**: Old username does not match.

      ```
      {
          "error": "Old username does not match"
      }
      ```
    - **400 Bad Request**: New username is the same as the old one.

      ```
      {
          "error": "New username is the same as the old one"
      }
      ```
    - **401 Unauthorized**: No user logged in.

      ```
      {
          "error": "No user logged in"
      }
      ```
    - **422 Unprocessable Entity**: Invalid request.

      ```
      {
          "error": "Invalid request"
      }
      ```
    - **500 Internal Server Error**: Internal Server Error.
      ```
      {
          "error": "Internal Server Error"
      }
      ```

### Change Email
Used for changes the email of the currently logged-in user.

* Endpoint: `/auth/change-email`
* Method: `PUT`
* Request Body:
```js
{
    "oldEmail": "...@example.com",
    "newEmail": "...@example.com"
}
```
* Response:
    - **200 OK**: Returns user information.
      ```
      {
          "message": "Email updated successfully!"
      }
      ```
    - **400 Bad Request**: Old email does not match.

      ```
      {
          "error": "Old email does not match"
      }
      ```
    - **400 Bad Request**: New email is the same as the old one.

      ```
      {
          "error": "New email is the same as the old one"
      }
      ```
    - **401 Unauthorized**: No user logged in.

      ```
      {
          "error": "No user logged in"
      }
      ```
    - **422 Unprocessable Entity**: Invalid request.

      ```
      {
          "error": "Invalid request"
      }
      ```
    - **500 Internal Server Error**: Internal Server Error.
      ```
      {
          "error": "Internal Server Error"
      }
      ```

### Change Photo Profile
Used for changes the profile photo of the currently logged-in user.

* Endpoint: `/auth/change-email`
* Method: `PUT`
* Request Body:
Multipart `from-data` with `key='newPhoto'`
* Response:
    - **200 OK**: Photo profile updated successfully.
      ```
      {
          "message": "Photo profile updated successfully",
          "url_photo": "https://storage.googleapis.com/....jpeg"
      }
      ```
    - **401 Unauthorized**: No user logged in.

      ```
      {
          "error": "No user logged in"
      }
      ```
    - **422 Unprocessable Entity**: Invalid request.

      ```
      {
          "error": "Invalid request"
      }
      ```
    - **500 Internal Server Error**: Internal Server Error.
      ```
      {
          "error": "Internal Server Error"
      }
      ```

## Challenge Service
The Challenge Service provides various functionalities related to language learning challenges. It helps users get random ASL and Bisindo sentences, view leaderboards, and update their scores. It ensures users can easily participate in challenges and track their progress.

### Get Random ASL Service
Used for retrieves a random ASL sentence and its associated score.

* Endpoint: `/challenge/random-asl-sentence`
* Method: `GET`
* Response: 
    - **200 OK**: Returns a random ASL sentence and score.
      ```
      {
          "sentence": "...",
          "score": ...
      }
      ```
    - **500 Internal Server Error**: Internal Server Error.
      ```
      {
          "error": "Internal Server Error"
      }
      ```

### Get Random Bisindo Service
Used for retrieves a random Bisindo sentence and its associated score.

* Endpoint: `/challenge/random-bisindo-sentence`
* Method: `GET`
* Response: 
    - **200 OK**: Returns a random Bisindo sentence and score.
      ```
      {
          "sentence": "...",
          "score": ...
      }
      ```
    - **500 Internal Server Error**: Internal Server Error.
      ```
      {
          "error": "Internal Server Error"
      }
      ```

### Get ASL Leaderboard
Used for retrieves the ASL leaderboard.

* Endpoint: `/challenge/leaderboard-asl`
* Method: `GET`
* Request Header:
```js
{
    `Authorization: Bearer <token>`
}
```
* Response: 
    - **200 OK**: Returns the ASL leaderboard.
      ```
      {
          "users": [
             {
                "username": "...",
                "asl_score": ...,
                "url_photo": "https://storage.googleapis.com/....jpg"
             },
          ]
      }
      ```
    - **500 Internal Server Error**: Internal Server Error.
      ```
      {
          "error": "Internal Server Error"
      }
      ```
### Get Bisindo Leaderboard
Used for retrieves the Bisindo leaderboard.

* Endpoint: `/challenge/leaderboard-bisindo`
* Method: `GET`
* Request Header:
```js
{
    `Authorization: Bearer <token>`
}
```
* Response: 
    - **200 OK**: Returns the Bisindo leaderboard.
      ```
      {
          "users": [
             {
                "username": "...",
                "bisindo_score": ...,
                "url_photo": "https://storage.googleapis.com/....jpg"
             },
          ]
      }
      ```
    - **500 Internal Server Error**: Internal Server Error.
      ```
      {
          "error": "Internal Server Error"
      }
      ```
### Update ASL Score
Used to updates the ASL score of the currently logged-in user.

* Endpoint: `/challenge/update-asl-score`
* Method: `PUT`
* Request Header:
```js
{
    `Authorization: Bearer <token>`
}
```
* Request Body:
```js
{
    "asl_score": "..."
}
```
* Response: 
    - **200 OK**: Score saved successfully.
      ```
      {
          "message": "...",
          "new_asl_score": ...
      }
      ```
    - **400 Bad Request**: Score is required.
      ```
      {
          "error": "Score is required"
      }
      ```
    - **401 Unauthorized**: No user logged in.

      ```
      {
          "error": "No user logged in"
      }
      ```
    - **500 Internal Server Error**: Internal Server Error.
      ```
      {
          "error": "Internal Server Error"
      }
      ```

### Update Bisindo Score
Used to updates the Bisindo score of the currently logged-in user.

* Endpoint: `/challenge/update-bisindo-score`
* Method: `PUT`
* Request Header:
```js
{
    `Authorization: Bearer <token>`
}
```
* Request Body:
```js
{
    "bisindo_score": "..."
}
```
* Response: 
    - **200 OK**: Score saved successfully.
      ```
      {
          "message": "...",
          "new_bisindo_score": ...
      }
      ```
    - **400 Bad Request**: Score is required.
      ```
      {
          "error": "Score is required"
      }
      ```
    - **401 Unauthorized**: No user logged in.

      ```
      {
          "error": "No user logged in"
      }
      ```
    - **500 Internal Server Error**: Internal Server Error.
      ```
      {
          "error": "Internal Server Error"
      }
      ```