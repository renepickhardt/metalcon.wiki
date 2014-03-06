# Eclipse

Guide created on `6th March 2014` with Eclipse Version `4.3.1`.

If you have trouble following the introductions, make sure your Eclipse is up to date.

## Plugin Installation

### General

Plugins can be installed in 3 Different ways:

* *Your Distributions Package Manager*
  
  This is the preferred way. To check if your distro hosts a package for the plugin do a simple search with your distros package manager (e.g. search for "eclipse maven").

* *Eclise Marketplace*
  
  The easiest way to install new plugins. Open the Marketplace (`Help -> Marketplace`), search for your plugin, and hit install.

  The Marketplace might not be available in your Eclipse installation. To install it:

  1. `Help -> Install new Software...`
  1. Select `All Available Site` in the `Work with` drop-down menu.
  1. Wait for the list of software to populate; sometimes it takes a very long time.
  1. Expand the `General Purpose Tools` group, and tick `Marketplace Client`.
  1. Click `Next`, accept the terms and conditions and click `Finish`.

* *Update site*

  This way should work for all plugins and distros.

  1. `Help -> Install new Software...`
  1. Click `Add...` in top right
  1. Paste Plugin Update Site into `Location`, click `Ok`.
  1. Select plugins you want to install, hit `Next`, accept terms and conditions and click `Finish`.

### Plugins

* [**m2e**](http://www.eclipse.org/m2e/) (Eclipse Maven Integration)
  
  Update site: [[http://download.eclipse.org/technology/m2e/releases]]

* [**EGit**](https://www.eclipse.org/egit/) (Eclipse Git Integration)

  Update site: [[http://download.eclipse.org/technology/m2e/releases]]

* Other plugins that might be interesting:
  * [Run Jetty Run](https://code.google.com/p/run-jetty-run/) - Run web applications with Jetty and Eclipse in one click.
  * [Vrapper](https://code.google.com/p/run-jetty-run/) - Vim like editing mode for Eclipse.

## Import code into new project

1. Checkout the source code, for example:
  * `git clone https://github.com/renepickhardt/metalcon.git`
  * `git checkout feature/middleware`

1. Start a new Project: `File -> New -> Java Project`
  * Uncheck `Use default location`
  * `Browse` to source directory.
  * Click `Next` and `Finish` until done.

1. If the code is built with Maven (most likely is)
  
  `Right-click Project -> Configure -> Convert to Maven Project`

1. If you wish*  to use Git Integration
  
  `Right-click Project -> Team -> Share Project -> Use Parent Folder`

## Settings

* *Hierarchical packages*

  `Click downward triangle in top-left of Package Explorer -> Package Representation -> Hierarchical`

  Greatly helps with browsing large code bases, as packages are no longer listed flat, but the hierarchical structure can easily be understood.

* `Window -> Preferences`
  * `General -> Editors -> Text Editors`
    * Set `Display tab width` to `4`.

      4 characters deep indentation is standard in the Java world.
    
    * Check `Insert spaces for tabs`.

      Spaces for tabs is the only way to have consistent indentation across multiple platforms.

    * Check `Show print margin`, and set `Print margin column` to `80`.

      Limiting line width to 80, enables side by side code comparison, and allows to work with small monitors. For a discussion on this topic see: [Stackoverflow: Is there  valid reason for enforcing a maximum width of 80 characters?](http://stackoverflow.com/questions/110928/is-there-a-valid-reason-for-enforcing-a-maximum-width-of-80-characters-in-a-code)

## Usage