## File Structure Hierarchy

```
phoenix
--appinfo
----info.xml
--apps
----files
------icon
------js
------src
------components
--------default.js
--------mixins.js
--core
--docs
--img
--src
----components
----libs
----mixins
----themes
----default.js
```

* **appinfo** - Contains information about the Phoenix client
* **apps** - Contains separate apps that will work with the Phoenix client.
eg. File browsing also works as an app named **file**
* **core** - Code CSS files etc.
* **docs** - Documentation
* **img** - Image assets
* **src** - Source directory for the Phoenix code

## Single Vue Instance
Initially the structure of Phoenix was such that developers could build standalone apps that would communicate with the main Vue instance via APIs. But later the project structure was altered to a single unified Vue instance. 

[Discussion](https://github.com/owncloud/phoenix/issues/146)

[Changes to the structure](https://github.com/owncloud/phoenix/pull/163)