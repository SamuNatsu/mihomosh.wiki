## TL; DR

Help is all you need

```sh
mihomosh config help
```

## Edit Configurations

It'll use editor from `EDITOR` environment variable or `vim` as fallback.

```sh
mihomosh config edit
```

## Edit Configurations with Specific Editor

You can provide editor command or editor executable file path here.

```sh
mihomosh config edit -e <Editor>
```

## Reset Configurations

> [!CAUTION]
> IT IS **DANGEROUS**!

Reset all your configurations, default template is [here](https://github.com/SamuNatsu/mihomosh/blob/master/src/includes/default_config.yaml).

```sh
mihomosh config reset
```

## View Configurations

> [!WARNING]
> It uses `less` for file viewing, please make sure you have installed it!

```sh
mihomo config view
```
