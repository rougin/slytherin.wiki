```json
    "scripts": {
        "post-install-cmd": [
            "Rougin\\Slytherin\\Installation\\Installer::deploy"
        ]
    }
```

The script above *deploys* a sample directory structure provided by Slytherin. If you don't like the directory structure below, you can always change it according to your needs. Slytherin does not limit you to stick with it.

* app
    * config
        * ```components.php```
            * contains list of components to be used by Slytherin
        * ```database.php```
            * provides an array of database configurations that can be used by other libraries
        * ```routes.php```
            * contains a list of routes to be used by a router library of your choice
    * resources
        * views
* public
    * ```.htaccess```
    * ```index.php```
* src
    * Components
    * Controllers
    * Models