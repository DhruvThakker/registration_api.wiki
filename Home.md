Welcome to the registration_api wiki!
# Registration API #
## Registration 
  Fetching Users present in Open edX platform with their id.
  Adding new users to Open edX Platform 

* **URL**
  /api/registration/v0/register/{user_id}<optional>

* **Method:**
  `GET`|`POST`

*  **URL Params**
    **Optional**
    <user_id>

* **Data Params**
    For post request following json is required-

    ```json 
    {
        "fullname"  : "<fullname>",
        "username"  : "<username>",
        "email"     : "<email>",
        "password"  : "<password>",
        "city"      : "<city>"
    }
    ```

* **Success Response:**

   * **Code:** 200 *SUCCESS*

     **Content:** 
     
        ```json
       [
            {
                "url": "http://10.129.103.53/api/registration/v0/register/1/",
                "id": 1,
                "username": "ecommerce_worker",
                "email": "ecommerce_worker@fake.email",
                "date_joined": "2017-04-11T09:39:58.070772Z"
            },
            {
                "url": "http://10.129.103.53/api/registration/v0/register/2/",
                "id": 2,
                "username": "honor",
                "email": "honor@example.com",
                "date_joined": "2017-04-11T11:04:09.659951Z"
            },
            {
                "url": "http://10.129.103.53/api/registration/v0/register/3/",
                "id": 3,
                "username": "audit",
                "email": "audit@example.com",
                "date_joined": "2017-04-11T11:04:15.523563Z"
            },
            {
                "url": "http://10.129.103.53/api/registration/v0/register/4/",
                "id": 4,
                "username": "verified",
                "email": "verified@example.com",
                "date_joined": "2017-04-11T11:04:21.632757Z"
            },
            {
                "url": "http://10.129.103.53/api/registration/v0/register/5/",
                "id": 5,
                "username": "staff",
                "email": "staff@example.com",
                "date_joined": "2017-04-11T11:04:26.609209Z"
            },
            {
                "url": "http://10.129.103.53/api/registration/v0/register/6/",
                "id": 6,
                "username": "admin",
                "email": "admin@example.com",
                "date_joined": "2017-04-12T05:15:02.875905Z"
            }
        ]
        ```
    * **Code:** 201 *CREATED*

        **Content:** 
     
        ```json
        {
        "id": <user_id> (provided by edX),
        "username": "<username>",
        "email": "email id"
        }
       ```

* **Error Response:**
 
 * **Code:** 403 *FORBIDDEN*

    **Content:** 
    
    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 401 *UNAUTHORIZED*

    **Content:** 

    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 404 *NOT FOUND*

    **Content:** 

    ```json
    { "detail": "Not Found" }
    ```

* **Sample Call:**

  ```bash
  curl -H 'Accept:application/json; indent=4' <edx host>/api/registration/v0/register/1/ -u admin:admin123
  curl -H 'Authorization: Bearer <Access Token>' <edx host>/api/registration/v0/register/
  ```

* **Notes:**
  Last Update - 04/07/2017