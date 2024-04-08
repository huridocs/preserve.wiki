WIP!

In order to enable Preserve features within Uwazi:
- Within the *settings* collection's only document, the `features` property should contain an entry for `preserve` with a `host` pointing to Preserve's URL and a `masterToken` entry with the Preserve's token used to create individual user tokens

Example:
```
 "features" : {
                "preserve" : {
                        "host" : "http://some.preserve.url.com:4000",
                        "masterToken" : "aa834fa237173618764abbbcdf",
                }
        }
```