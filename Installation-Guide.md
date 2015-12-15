# Wordpress Project Boilerplate
An internal Wordpress Theme boilerplate for handling new WordPress-based projects.
* bower
* nodejs & npm
* WP Cli (Optional, but recommended)

## Installation
### Dependencies
#### Bower Packages
We use the same bower packages as the [Rapid Web Project Workflow](https://github.com/rapidwebltd/rapidweb-project-boilerplate/wiki/Installation-Guide#bower-packages).

#### Gulp Tasks
We use the same gulp tasks as the [Rapid Web Project Workflow](https://github.com/rapidwebltd/rapidweb-project-boilerplate/wiki/Installation-Guide#gulp-tasks).

### Installing the theme itself
#### Via WP Cli
```
wp theme install https://github.com/rapidwebltd/wordpress-project-boilerplate/archive/master.zip --activate
```
#### Via the manual method
Download the [zip file](https://github.com/rapidwebltd/wordpress-project-boilerplate/archive/master.zip) and extract it to the `wp-content/themes/` folder of your existing Wordpress Installation. 

<!-- ### Change Theme Information !-->
## Theme Structure
```
js/ - Unminified JS files
layout/ - Site image assets
layout_inc/head-script.php - <head> element including CSS include
layout_inc/header.php - Header include
layout_inc/nav.php - Navigation bar include
layout_inc/footer.php - Footer include
layout_inc/footer-script.php - Page specific & global JS includes / any deferred assets loading via JS goes here 
less/ - Unminified LESS files
public/css/ - Minified CSS file
public/js/ - Minified & Concatenated JS file

```