`ARGS` is an instance of the `CommandLineArgs` class provided with the local package.

This class offers these methods to investigate the command line arguments you received:

## `has_switch`, `get_switch`, `is_switch_enabled` (name, case_sensitive = false)
Use these functions to look for switches in the command line.<br/>
* `has_switch` simply returns `true` or `false`, indicating whether a switch does exist at all<br/>
* `get_switch` returns either `undefined`, if the switch does not exist, or a struct containing two members:<br/>`name`: The name of the switch, and<br/>`op`: The _operator_ of the switch. This can be any character from the `ARGS_SWITCH_IDENTIFIERS` macro set in `CommandLine_Configuration`, by default `+`, `-` and `/ `<br/>
* `is_switch_enabled` is a convenience shortcut to look for a switch and returns true only, if the operator of the switch is `ARGS_SWITCH_ENABLED` (a `+` by default)


Returns true, if the command line contained a switch with the specified name.\
If you also need to know, whether the switch has a specific operator (`+`, `-`), you should use `get_switch` (see below).

Example:\
Commandline given: `yourgame.exe +debug +console -log`\
contains 3 switches:
|switch|operator (op)|
|---|---|
|`debug`|`+`|
|`console`|`+`|
|`log`|`-`|

So, at startup, you could look for your switches like this:
```js
// For switches, it's best to map the args to your own variables used in the game
run_debug_mode = (ARGS.has_switch("debug") && ARGS.get_switch("debug").op == "+");

```

### get_switch