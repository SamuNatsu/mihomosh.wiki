## List Profiles

You can use alias `ls` to replace `list`.

```sh
mihomosh profile list
```

Each profile has a UUID, it'll be used for searching this profile.

## Create New Profile

You can use alias `add` to replace `new`.

```sh
mihomosh profile new
```

## Delete Profile

> [!CAUTION]
> IT IS **DANGEROUS**!

You can use aliases `del` and `rm` to replace `new`.  
UUID or name of the profile can be use to specify the profile.

```sh
mihomosh profile delete <UUID or Name>
```

## Edit Profile Configurations

Edit what you have write when you created the profile.  
UUID or name of the profile can be use to specify the profile.

```sh
mihomosh profile edit-configs <UUID or Name>
```

## Edit Profile Data

Edit profile data that will be passed to Mihomo.  
UUID or name of the profile can be use to specify the profile.

```sh
mihomosh profile edit-data <UUID or Name>
```

## View Profile Configurations

> [!WARNING]
> It uses `less` for file viewing, please make sure you have installed it!

UUID or name of the profile can be use to specify the profile.

```sh
mihomosh profile view-configs <UUID or Name>
```

## View Profile Data

> [!WARNING]
> It uses `less` for file viewing, please make sure you have installed it!

UUID or name of the profile can be use to specify the profile.

```sh
mihomosh profile view-data <UUID or Name>
```

## View Profile Rules

> [!WARNING]
> It uses `less` for file viewing, please make sure you have installed it!

UUID or name of the profile can be use to specify the profile.

```sh
mihomosh profile view-rules <UUID or Name>
```
