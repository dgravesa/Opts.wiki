

```c++
#include "Opts.hpp"

static Option options[] =
{
    { "help", 'h', NO_ARG, NULL }, // this option does not take an argument
    { "seed", 's', OPTIONAL_ARG, "set seed value" }, // this argument takes an optional argument
    { "output", 'o', REQUIRED_ARG, "set output file" }, // this argument requires an argument
    { 0, 0, 0, 0 } // stop option
};
```

