The login route redirects the user to the hosted login pages -

https://docs.stormpath.com/guides/using-id-site/#sending-a-user-to-the-id-site-to-authenticate--sign-up

Route URL: `/login`

Method: `GET`

Parameters: 

- `next` - The destination URL after successful login

The destination URL could be stored in the `state` parameter when calling `build_id_site_redirect_url` and later used by [[Stormpath callback]] to redirect user to the destination page.