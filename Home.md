![Opts logo](https://github.com/dgravesa/Opts/blob/master/logo.png)

# What is Opts?

**Opts** is a header-only utility for command line parsing in C++ based loosely on GNU [getopt](https://www.gnu.org/software/libc/manual/html_node/Getopt.html).
Using the `OptHandler` class, users can implement command line options quickly based on POSIX conventions.
This class provides two methods for retrieving options: `OptHandler::getOpt` retrieves option code characters and their corresponding arguments, while `OptHandler::getNonOptArg` retrieves non-option command line arguments.
Opts accepts both short options and long options.
Additionally, users may print a simple usage dialog based on the configured options array with the `OptHandler::printUsage` method.