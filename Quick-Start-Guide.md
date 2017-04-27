## Including Opts in your code

To use Opts, simply `#include "Opts.hpp"` in your code and copy this header into your local directory.
Alternatively, copy the header into an install location, such as /usr/local/include on UNIX systems, and `#include <Opts.hpp>` instead.

## Creating an options array

```c++
static Option options[] =
{
    { "help", 'h', NO_ARG, NULL },                   // this option does not take an argument
    { "seed", 's', OPTIONAL_ARG, "set seed value" }, // this option takes an optional argument
    { NULL, 'o', REQUIRED_ARG, "set output file" },  // this option requires an argument
    { 0, 0, 0, 0 }                                   // stop option
};
```

Each option consists of four fields: a long ID, a short ID, a type, and a description.
The long ID and description fields are optional and may be ignored by setting to NULL.
All options must have a unique, alpha-numeric short identifier.
The '?' character is reserved for handling errors such as an unrecognized option or a missing argument.
The type field must be set to `REQUIRED_ARG`, `OPTIONAL_ARG`, or `NO_ARG`.
The description field is only used by `OptHandler::printUsage` to explain what the option does.
An option of all zeroes is required to denote the end of the array.

## Configuring OptHandler

Initialization function:
```c++
OptHandler opt_handler;
...
opt_handler.init(options, argc, argv);
```

Constructor:
```c++
OptHandler opt_handler(options, argc, argv);
```

Use `OptHandler::init` or the corresponding constructor to configure the option parser.
The initialization function expects an array of options as specified above as well as `argc` and `argv`, arguments to the main function.
After initialization, the options array should not be altered or freed as the internal structure of `OptHandler` retains pointers to the array members.

## Parsing options with OptHandler

```c++
char opt_code;
std::string opt_arg;

while (opt_handler.getOpt(opt_code, opt_arg))
{
    switch (opt_code)
    {
        case 'h':
            ...

        case 's':
            ...

        case 'o':
            ...

        case '?': // error occurred
            ...

        default:
            break;
    };
}
```

Options are parsed using the `OptHandler::getOpt` method.
The method returns true until all options have been parsed or until a stop option "--" is detected.
If an error is detected, the method will still return true, but the option code will be set to '?', which allow developers to decide how to exit.
Any subsequent calls to `OptHandler::getOpt` will return false after an error is detected.
All command line arguments starting with a hyphen are assumed to be options.