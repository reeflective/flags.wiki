
This page contains additional details and features for generating commands.

## Global parsing options

Global parsing options are inherited from the `octago/sflags` library. If you
have gone through the [validations page](./Validations), you will have seen how to pass options 
to the `Generate()` function.

You can find a list of the global parsing options and their effect in the other
[godoc file](https://github.com/reeflective/flags/flags.go) of the flags library: this file is in the root package, while the
one you might have encountered until now is in the `gen/flags` package.

Below is an example of multiple parsing options being passed to `Generate()`:
```go
package main

import (
	"github.com/reeflective/flags"
	"github.com/reeflective/flags/example/commands"
	genflags "github.com/reeflective/flags/gen/flags"
	"github.com/reeflective/flags/validator"
)

func main() {
	var opts []flags.OptFunc
        
    // Default parsing behavior
    opts = append(opts, DescTag("help")) // Use a custom description tag in addition to the builtin ones.
    opts = append(opts, FlagDivider("_")) // Generate `flag_name` instead of `flag-name`.

    // This option is seldom used:
    // If you pass a struct where every field is to be transformed
    // into a flag, you don't have to use struct tags: with this
    // option, all fields are generated into a flag object.
    opts = append(opts, ParseAll())
        
    // Add a validator handler
	opts = append(opts, flags.Validator(validator.New()))
        
    rootData := commands.Root{}
        
    // Pass the options to the generation function
	rootCmd := genflags.Generate(rootData, opts...)
}
```

Users coming from `github.com/octago/sflags` will notice all of the legacy options
have been kept, and that `ParseAll()` has been added, as in the present library,
struct fields not tagged as flags will not considered and generated.

## Use in closed-loop applications

If you happen to use the [github.com/reeflective/console](https://github.com/reeflective/console) library, you need a mechanism
to reset the commands to a blank state after each execution. Additionally, the console
library making use of `carapace` to provide the completions (which continually parse the
command-line onto the target commands/flags/args), there is twice the need for a reset.

So actually, the `console` application does not need you to bind anything: it will take
care of binding all the reset routines for you. They will run after each completion
and after command execution.

The `gen/flags` provides the simple function I've just been describing. It is shown
here mostly for informative purposes:
```go
// WithReset registers a function to cobra finalizers: when invoked, this function
// will create a new instance of the command-tree struct passed to Generate(), will
// rescan it and bind new commands with their blank/default state.
// This should normally only be used if you are using commands within a closed
// loop Go program/shell, where commands will be invoked more than once.
//
// The associated function is returned, so that programs can reuse it at other times.
func WithReset() func() {
	cobra.OnFinalize(onFinalize)
	return onFinalize
}
```

Users who would happen to use the flags library and intersperse its generated commands
with classic cobra commands, however, will need to call this `WithReset()` command somewhere.
