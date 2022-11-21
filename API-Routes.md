# [Return Home](https://github.com/alkezz/Behance-GroupProject-2022/wiki)

## Authenticate

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/auth/
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
        {
            "id": "self.id",
            "username": "self.username",
            "email": "self.email",
            "first_name": "self.first_name",
            "last_name": "self.last_name",
            "user_image": "self.user_image",
            "banner_image": "self.banner_image"
        }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/auth/login
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
       {
            "id": "self.id",
            "username": "self.username",
            "email": "self.email",
            "first_name": "self.first_name",
            "last_name": "self.last_name",
            "user_image": "self.user_image",
            "banner_image": "self.banner_image"
        }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": "error-list",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/auth/signup
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
            "username": "username",
            "email": "email",
            "password": "password",
            "first_name": "first_name",
            "last_name": "last_name"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
            "id": "self.id",
            "username": "self.username",
            "email": "self.email",
            "first_name": "self.first_name",
            "last_name": "self.last_name",
            "user_image": "self.user_image",
            "banner_image": "self.banner_image"
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: User already exists with the specified username
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
    }
    ```

## Projects

### Get all Projects

Returns all the projects.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/projects/
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
            "id": "1",
            "name": "cool project",
            "description": "it's pretty cool",
            "appreciations": "0",
            "images": "https://image1.com", "https://image2.com"
    }
    ```

### Get details of a Project from an id

Returns the details of a spot specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/projects/:spotId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
         {
            "id": "1",
            "name": "cool project",
            "description": "it's pretty cool",
            "appreciations": "0",
            "images": "https://image1.com", "https://image2.com"
           }
    ```

* Error response: Couldn't find a Project with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:
    "No such project with id of :id"
   

### Create a Project

Creates and returns a new spot.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/projects/
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
          {
            "name": "cool project",
            "description": "it's pretty cool",
            "user_id": "1",
            "images": "https://image1.com", "https://image2.com"
          }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
            "id": "1"
            "name": "cool project",
            "description": "it's pretty cool",
            "appreciations": "0",
            "images": "https://image1.com", "https://image2.com"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Name is required"
    }
    ```

### Edit a Project by its ID

Edit and return a Project specified by id.

* Require Authentication: true
* Require proper authorization: Project must belong to the current user
* Request
  * Method: PUT
  * URL: /api/projects/:id
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
            "name": "new cool project",
            "description": "it's pretty awesome",
            "images": "https://image4.com", "https://image5.com"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
            "id": "1"
            "name": "new cool project",
            "description": "it's pretty awesome",
            "appreciations": "0",
            "images": "https://image4.com", "https://image5.com"
    }
    ```

* Error response: Couldn't find a Project with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "No such project with id of :id"
    }
    ```

*Error response: Can't edit a project not owned by you
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Can not edit project not owned by you"
    }
    ```

### Delete a Project

Deletes an existing Project.

* Require Authentication: true
* Require proper authorization: Project must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/projects/:id/
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Project Successfully Deleted"
    }
    ```

* Error response: Couldn't find a Project with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "No such project with id of :id",
    }
    ```

*Error response: Can't edit a project not owned by you
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Can not delete project not owned by you"
    }
    ```

### Upload an Image to a project

Helper route that uploads images to the project

* Require Authentication: true
* Require proper authorization: Project must belong to the current user
* Request
  * Method: POST
  * URL: /api/projects/upload
  * Body: 

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "images": "[list of image urls"]
    }
    ```

## Comments

### Get all Comments by a Project's id

Returns all the comments that belong to a project specified by id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/comments/:id/comments
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    "comments": {
      "id": "1",
      "comment": "nice project",
      "user": {
            "id": "1",
            "username": "demo",
            "email": "demo@aa.io",
            "first_name": "demo",
            "last_name": "user",
            "user_image": "https://someimage.png",
            "banner_image": "https://someimage.png"
       },
    }
    ```

### Create a Comment for a Project based on the Projects's id

Create and return a new comment for a project specified by id.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/comments/:id/comments
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "comment": "nice project"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     "comments": {
      "id": "1",
      "comment": "nice project",
      "user": {
            "id": "1",
            "username": "demo",
            "email": "demo@aa.io",
            "first_name": "demo",
            "last_name": "user",
            "user_image": "https://someimage.png",
            "banner_image": "https://someimage.png"
       },
    }
    ```

### Edit a Comment

Update and return an existing comment.

* Require Authentication: true
* Require proper authorization: Comment must belong to the current user
* Request
  * Method: PUT
  * URL: /api/comments/:id
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "comment": "awesome project"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "comments": {
      "id": "1",
      "comment": "awesome project",
      "user": {
            "id": "1",
            "username": "demo",
            "email": "demo@aa.io",
            "first_name": "demo",
            "last_name": "user",
            "user_image": "https://someimage.png",
            "banner_image": "https://someimage.png"
       },
    }
    }
    ```

### Delete a Comment

Delete an existing comment.

* Require Authentication: true
* Require proper authorization: comment must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/comments/:id/delete
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Comment successfully deleted"
    }
    ```

* Error response: Not owned by current user
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Unauthorized"
    }
    ```

## Following

### Follow a user

Follows a user and returns the user's followers.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/users/:id/follow_/:id2
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
     "followers": {
            "id": "2",
            "username": "johnB",
            "email": "john@aa.io",
            "first_name": "John",
            "last_name": "Boe",
            "user_image": "https://someimage.png",
            "banner_image": "https://someimage.png"
     }
    }
    ```

### Unfollow a user

Unfollows user and returns current users followers

* Require Authentication: true
* Request
  * Method: DELETE
  * URL: /api/users/:id/follow_/:id2
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "followers": {
            "id": "2",
            "username": "johnB",
            "email": "john@aa.io",
            "first_name": "John",
            "last_name": "Boe",
            "user_image": "https://someimage.png",
            "banner_image": "https://someimage.png"
     }
    }
    ```

## Appreciations

### Get Current User's Appreciations

Returns the session user's appreciations

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/users/:id/appreciations
  * Body:

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

       ```json
    {
      "Project_ids": [
       "list of project ids user liked"
     ]
    }
    ```

### Like a project

Allows user to like a project

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/projects/:id/appreciates/:id2
  * Headers:
    * Content-Type: application/json
  * Body:

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
   {
      "Project_ids": [
       "list of project ids user liked"
     ]
    }
    ```

### Unlike a project

Delete an existing like on a project.

* Require Authentication: true
* Require proper authorization: Appreciation must belong to current user
* Request
  * Method: DELETE
  * URL: /api/projects/:id/appreciates/:id2
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
      "Project_ids": [
       "list of project ids user liked"
     ]
    }
    ```

## User

### Get User by username

Returns a user by it's username

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/users/username/:un
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
            "id": "2",
            "username": "johnB",
            "email": "john@aa.io",
            "first_name": "John",
            "last_name": "Boe",
            "user_image": "https://someimage.png",
            "banner_image": "https://someimage.png"
            "projects": {
            "id": "1"
            "name": "new cool project",
            "description": "it's pretty awesome",
            "appreciations": "0",
            "images": "https://image4.com", "https://image5.com"
            }
      }
    ```

* Error response: Couldn't find a user with that username
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "No User found",
    }
    ```

### Get Current Users Followers

Returns the current users followers

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/users/:id/follows
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    { 
    "current_followed_user_ids": "[]", 
    "followed_by_user_ids": "[]"
    }
    ```