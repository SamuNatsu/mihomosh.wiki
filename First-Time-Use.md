`mihomosh` uses RESTful API to control Mihomo, and write profile data directly into Mihomo's configuration file.  
Therefore, some configurations should be set on the first time of your use.

You should execute the command below to edit `mihomosh` configurations:

```sh
mihomosh config edit
```

> ![TIP]
> You can find the default configurations template file [here](https://github.com/SamuNatsu/mihomosh/blob/master/src/includes/default_config.yaml).

Command above would open the editor based on `EDITOR` environment variable or `vim` as fallback, if you want to use other editor (such as `nano`), please use option `-e` to specify editor command or executable file path:

```sh
mihomosh config edit -e nano
```
