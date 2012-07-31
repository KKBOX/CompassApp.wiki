Compass.app v1.17 has built-in Sass/Compass prerelease version support.

### 1. Choose "Beta" Compass version in preference panel

![Preference - Compass](assets/preference-compass.png)

### 2. Create Compass extension folder

From Compass 0.11, extensions that are installed into `~/.compass/extensions`
will be automatically available to all your compass projects. Please
also check [[Use Compass Extensions]] first.

```
mkdir -p ~/.compass/extensions
open ~/.compass/extensions
```

### 3. Download latest Susy pre

1. Choose "Download as zip" in the [download page](https://github.com/ericam/susy/downloads) on GitHub.
2. Unzip it and rename the folder to "susy". **IMPORTANT**
3. Move "susy" folder to `~/.compass/extensions`.

![Screenshot: .compass/extensions folder](assets/install-susy-pre-folder.png)

----

Done. Please restart Compass.app.

![Screenshot: Compass.app](assets/install-susy-pre-compassapp.png)