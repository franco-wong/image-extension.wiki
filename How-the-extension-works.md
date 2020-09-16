## Summary
The extension flow is a straight-forward process that could be subject to change in future iterations. Currently, each time a user browses to a new web page, images are queried out to populate an image gallery rendered from the extension. An observer is also initialized to watch for changes in the DOM to handle cases like lazy-loaded images. OAuth 2.0 access tokens are required to upload images to GDrive servers.

## OAuth 2.0 explained
According to the standard, there are four grant types described to handle the authorization code flow. The extension makes use of the implicit grant type as it was built explicitly to handle client-side apps written in JavaScript. The extension (client) is issued an access token directly when the authorization succeeds. Since there are no intermediate credentials issued, thus the grant type is considered "implicit".

- This grant type is not recommended to use. Changes will be made to switch to the authorization code flow instead.
