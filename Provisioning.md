Provisioning is done via the API and is annoying.

You're going to want to do something like this:

```
curl -X POST -H 'Content-Type: application/json' -H 'github_login: lampholder' -H 'github_auth_token: AUTH123AUTH123AUTH123AUTH123AUTH123AUTH123' https://matrix.org/tokenizer/api/somedude/templates/12 -d '{"startDate": "2018-04-16"}'
```

And then you're going to want to check that it worked by visiting https://domain/mount/admin/review/somedude