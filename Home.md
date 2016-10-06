# API

## Authentication

* Login: `/api/v1/login/ POST: username, password`
* Signup: `/api/v1/signup/ POST: username, email, password`

## Snippets
Send for all requests in the header: `X_SNIPPET_TOKEN: user_token`

* Get all snippets for current user: 
* Create Snippet: `/api/v1/snippets/ POST: name, content, language`