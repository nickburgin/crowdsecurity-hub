Parse Docker Distribution registry (`registry:2` and `registry:3`) logs for failed htpasswd logins.

Every failed login, for an unknown user or a wrong password, logs one
`basic authentication challenge ... authentication failure` warning in both
registry 2.x and 3.x. The parser counts that line and sets
`evt.Meta.log_type` to `docker-registry_failed_auth`.

It does not parse:
 - the `invalid authorization credential` challenge, which every docker client triggers with its first, credential-less request
 - the lines that name the user, because registry 3.x omits them for unknown users and counting them too would count each failure twice

Use the label `type: docker-registry` in the acquisition.
