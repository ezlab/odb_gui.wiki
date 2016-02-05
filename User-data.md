User data is a single record -

```
{
    "username": "text", 
    "fullName": "text", 
    "showAgreement: boolean,
    "status": "text" 
}
```

For non-authenticated user the service does not return any data, i.e. no `data` attribute in the [[Results envelope]].

When `showArgeement` field is `true` the user will see the popup window with the User Agreement to confirm.