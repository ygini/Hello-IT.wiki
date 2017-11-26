# Restrict Hello-IT features

For security reasons you might want to enforce some restrictions on Hello IT built-in features.

All the following option need to be set at the root the main preference domain:

| Key           | Type                                            | Description                     |
| ------------- | ----------------------------------------------- | ------------------------------- |
| allowSubdomains | Boolean (default to NO)| Allow Hello-IT to load [[Preferences subdomain| user's subodmain]] |
| denyUserWritableScript | Boolean (default to NO)| Limit the scripted item feature to load script writable by the end user |