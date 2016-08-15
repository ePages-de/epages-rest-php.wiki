It's very easy to use and configure the SDK. For configuring everything you can create a *config.json* file in the via git cloned folder, in parallel to the PHP archive file or vendor folder.

## Structure of config.json
This is a example configuration structure.
```json
{
    "logging":
    {
        "level":        "NOTIFICATION",
        "output":       "SCREEN",
        "outputfile":   null
    },
    "formatting":
    {
        "image":
        {
            "formatters": ["IMAGE", "NEWLINE"],
            "classes": ["testClass1", "testClass2"],
            "id": "testID",
            "attributes":
            {
                "testAttribute1": "testValue1",
                "testAttribute2": "testValue2"
            }
        },
        "bold":
        {
            "formatters": ["BOLD", "NEWLINE"],
            "classes": ["testClass1", "testClass2"],
            "id": "testID",
            "attributes":
            {
                "testAttribute1": "testValue1",
                "testAttribute2": "testValue2"
            }
        }
    }
}
```
### Logging
The internal Logger could be preconfigured via the *logging* object. You can find everything about this in the [[Logging]] section.

### Formatting
This SDK can preformat every attribute easily. Defining these Formatters are made in the *formatters* JSON object. You can find description about [[Formatting]] in the correct wiki section.