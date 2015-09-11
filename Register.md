The register route redirects the user to the hosted registration (Create Account) pages -

https://docs.stormpath.com/guides/using-id-site/#sending-a-user-to-the-id-site-to-authenticate--sign-up

Route URL: `/register`

Method: `GET`

Parameters: 

- `next` - The destination URL

When calling `build_id_site_redirect_url` the `path` parameter should be set to `/#/register`