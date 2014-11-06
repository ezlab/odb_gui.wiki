The data services return result in JSON format using the following structure:

```

{
    "status":"ok",
    "data": ...
}

```

Paginated results should include additional `count` attribute with the total number of available data items

```

{
    "status":"ok",
    "count": 1358,
    "data": [...]
}

```

The `status` attribute should be `ok`. Any other value indicates the server-side exception and will trigger an error in the client. The value of the `message` attribute will be shown as an error message to the user.

```
{
    "status": "error",
    "message": "Cannot connect to the database"
}
```
The _error_ result should be still send normally with 200 status code. However caching should be disabled using appropriate response headers.