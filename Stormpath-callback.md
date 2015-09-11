The callback route handles redirect from stormpath hosted login screens back to our app -

https://docs.stormpath.com/guides/using-id-site/#consuming-responses-from-the-id-site-to-your-application

Route URL: `/stormpath`

Method: `GET`

Parameters: handled by stormpath API function

This route retrieves account id (href) and status via call to `handle_id_site_callback` and stores account href in the secure session cookie for [[Cookie-based authentication]].