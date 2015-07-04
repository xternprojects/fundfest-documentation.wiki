<b>Base URL: https://fundfest-backend.herokuapp.com/api</b>

### GET /projects?page=NUMBER

<i>Response:</i>

    {
        "count": NUMBER,
        "page": NUMBER,
        "pageSize": NUMBER,
        "projects": [
            {
                "name": STRING,
                "description": STRING,
                "category": STRING
            },
            ...
        ]
    }

### POST /projects

<i>Request:</i>

    {
        "name": STRING,
        "description": STRING,
        "category": STRING
    }

<i>Response:</i>

If created/updated: <b>200 OK</b>
    
    { } (empty payload)

If failed: <b>400 Bad Request</b>

    {
        "error": STRING
    }