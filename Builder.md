# Builder

## `Builder::loadPart($part)`
> `$part::String` The name of the part in the parts folder

Includes the part from "build/parts".

## `Builder::loadSite()`
Includes the current site from the "build/sites" folder. The current site is determined by `$_GET['loc']`. Loads the specified homepage if the location is undefined. Loads the specified 404 page if the site could not be found.

## `Builder::loadJS()`
Includes all the js files in "assets/js" and as well as the "\*.js.php" files in "assets/js". The "\*.js.php" files will get executed like any other php file and then included as a js. Also includes the site specific js files in the site folder and the js files of the modules.

## `Builder::loadCSS()`
Includes all the css files in "assets/css" and as well as the "\*.css.php" files in "assets/css". The "\*.css.php" files will get executed like any other php file and then included as a css. Also includes the site specific css files in the site folder and the css files of the modules.

## `Builder::loadFonts()`
Includes all the fonts in "assets/fonts". Must be a "\*.ttf" or "\*.otf" file.

## `Builder::getLoc()`
> `$return::String` The name of the current location

Returns the name of the current location for site specific functions (e.g. including a js only on a couple sites)