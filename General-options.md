## General options applying to all download types
Options listed on this page apply to all download types and thus can be used in any ModDirector configuration file.

### Hashing
Often you want to validate, that the file you downloaded is the file you expect. You may do so using the `hash` key on a configuration file:
```json
{
    "url": "https://my-mod.com/download/mod.jar",
    "hash": {
        "algorithm": "SHA-256",
        "value": "fb7b04aeb26dfa82eb28807f282e7acd130630358e44d6cee189f313e02b5cb9"
    }
}
```
Validating however is currently subject to change.

