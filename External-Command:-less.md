# less

## Caveats

Normally, the command `less` works just like it does on other platform.

However, due to the fact that it shares some data globally, running multiple `less` instances at the same time (e.g. in different terminal windows) would make it behave weirdly or even fail.