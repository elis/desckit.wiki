### Version 0.0.6

* Updated code and dependencies for modern libs - the code-rot is real, folks
* Added option to set the generated images as wallpapers - only windows support for now I'm afraid, I'm only working on a windows machine, so if you want other platforms support, feel free to write a few lines of code and send a pull request!
* Changed the weather module from Yahoo! weather to forecast.io

### Version 0.0.51

* Removed old deskcs, and created a new one called `base-desck`, check it out if you're looking to create your own descks
* Fixed some problems with Desck object and rendering (see #9)

### Version 0.0.5

* Refactored a bunch of code, much cleaner now, and better running

* Added support for rendering multiple descks at the same time

* Changed output directory of rendered descks to `/desckit/public/cache/[DESCK_NAME]` where `[DESCK_NAME]` is the desck used to generate the output

* ImageMagick is now required to visit the front-end

* New front-end: ![Front-End](http://i.imgur.com/wvWSsXC.png)
