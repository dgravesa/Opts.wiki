

```c++
#include "Opts.hpp"

static Option options[] =
{
    { "help", 'h', NO_ARG, NULL },                   // this option does not take an argument
    { "seed", 's', OPTIONAL_ARG, "set seed value" }, // this option takes an optional argument
    { NULL, 'o', REQUIRED_ARG, "set output file" },  // this option requires an argument
    { 0, 0, 0, 0 }                                   // stop option
};
```

