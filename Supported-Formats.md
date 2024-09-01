## Switches
Any argument starting with `-`, `+` or `/` will be considered a _switch_.

Examples are:\
`yourgame.exe -debug` (to turn debug _off_) or\
`yourgame.exe +debug` (to turn debug _on_)

## Options
Any argument starting with `--` will be considered an _option_.

Example:\
`yourgame.exe --fullscreen`

## Commands
Any argument containing a `:` or `=` character will be considered a _command_.

Example:\
`yourgame.exe log=logs/run.log`
