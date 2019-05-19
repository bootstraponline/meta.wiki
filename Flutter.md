# Path setup

~/.bash_profile

```
# flutter
export PATH="$PATH:$HOME/flutter/bin"
export PATH="$PATH:$HOME/flutter/.pub-cache/bin"
export PATH="$PATH:$HOME/flutter/bin/cache/dart-sdk/bin"
```

# Flutter Web

Flutter web requires changing imports. Not compatible with published packages.

- https://github.com/flutter/flutter_web/blob/master/docs/migration_guide.md