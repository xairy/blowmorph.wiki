# Demo

The demo can be found in the [Releases](https://github.com/xairy/blowmorph/releases) section.

# Coding style

We are currently switching to [Google coding style](https://code.google.com/p/google-styleguide/).

To set up pre-commit hook for style checking add the following to .git/hooks/pre-commit:

```
#!/bin/sh

./checkstyle.py
RESULT=$?
[ $RESULT -ne 0 ] && exit 1
exit 0
```

# Screenshots

![](https://raw.githubusercontent.com/wiki/bmteam/blowmorph/screenshots/1.png)

![](https://raw.githubusercontent.com/wiki/bmteam/blowmorph/screenshots/2.png)

![](https://raw.githubusercontent.com/wiki/bmteam/blowmorph/screenshots/3.png)

![](https://raw.githubusercontent.com/wiki/bmteam/blowmorph/screenshots/4.png)

![](https://raw.githubusercontent.com/wiki/bmteam/blowmorph/screenshots/5.png)

Have fun!
