## System Requirement

Compass.app has been tested in:

* Windows: Windows 7/Vista/XP
* Mac OS: 10.5, 10.6 32/64bit
* Linux: Arch Linux 32/64bit

Compass.app is written in JRuby, so you must install JRE(Java Runtime Environment) first.

## What version of Sass/Compass do you run?

Compass.app 1.2 includes two Compass versions:

* Sass 3.1.0.alpha + Compass 0.11.beta.5 (new default)
* Sass 3.0.24 + Compass 0.10.6 (stable version, older syntax)

You can also specify your own gem path if you want.

## I do not need compass_app_log.txt, how do I remove it?

You can uncheck "Log File" option in Preference > Notification.

## How do I remove the line comment in CSS?

You can add "line_comments = false" in config.rb, and re-watch the project folder.

## How do I generate minified CSS?

You can add "output_style = :compressed" in config.rb, and re-watch the project folder.

## What web server does you use?

We use WEBrick, which is a tiny web server and good for development & testing purpose.

We have included WEBrick in Compass.app 1.2, it can run WEBrick when you watch a project folder.

## What it livereload?

[livereload](https://github.com/mockko/livereload) applies CSS/JS changes to Safari or Chrome w/o reloading the page (and autoreloads the page when HTML changes).

We have included livereload in Compass.app 1.2, it can run livereload when you watch a project folder.

You have to install [[livereload browsers extensions]] to use this feature.