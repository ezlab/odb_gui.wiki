The registered users can upload files. We are using [Flow.js](https://github.com/flowjs/flow.js) library to allow uploading very large files. The library communicates with the server via [[Upload requests]].

The server also responds to [[Files request]] returning the list of uploaded files in the users directory. The [[Analyses request]] returns the list of completed analyses of user data.

The [[Run request]] triggers analysis of the selected file. The [[File request]] and [[Analysis request]] allow deleting or publishing the file and analysis data.