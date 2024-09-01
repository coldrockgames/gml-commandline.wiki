`ARGS` is an instance of the `CommandLineArgs` class provided with the local package.

This class also captures all [GameMaker Command Line Parameters](https://manual.gamemaker.io/monthly/en/Settings/Command_Line_Parameters.htm).

> [!TIP]
> It is worth to note, that the _GameMaker Command Line Arguments_, according to the documentation above, all start with a `-` character, and not with `--`. So, the `ARGS` class will interpret all these parameters as _switches_ (see below).

Use these methods to investigate the command line parameters you received:

```js
ARGS
    .count
    .exe_name

    .has_switch(...)
    .get_switch(...)
    .is_switch_enabled(...)

    .has_option(...)

    .has_command(...)
    .get_command(...)
```

## `count` and `exe_name`
Those variables hold the number of parameters specified and the name of the executable that is currently running.

## All other functions
All other functions receive _two arguments_:

* `name` -- The name of the switch/option/command you are looking for
` `case_sensitive` -- Default is `false`, whether to do a case_sensitive search for the name or not (in almost all thinkable scenarios you will want to leave this at its default value of `false`)

---

To see, how this can work in your game, take a look at the [[Example Code]] page.
