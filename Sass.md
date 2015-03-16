# Sass

## Changelog
**03/15/2015**
* Added in Wysiwyg style export to Wordpress editor. 
* Grouped sass files for better usability. 

**03/11/2015**
* Added in Sass globbing support.

**02/28/2015**
* Added in EJS template support.
* Added in more detailed error messages for Sass.

**02/20/2015**
* Added in Media Query Sync modules.
* Updated packages
* Reworked LiveReload -- no longer does it continue to run after a single task
* Added in samples for symbols & sprites

**01/27/2015**
* We are using libsass for faster processing. 
* Sass Globbing is no more, all new sass files need to be add in manually through an `@import`. See `_all.scss` in folders where sass globbing was a thing. This is due to having moved to libsass.
* Updated [font mixins and usage](https://github.com/40Digits/gulp-starter/wiki/Sass#fonts)
* Updated [media query mixin and usage](https://github.com/40Digits/gulp-starter/wiki/Sass#media-queries)
* Updated [color usage and best practices](https://github.com/40Digits/gulp-starter/wiki/Sass#colors)

***

## Template Structure
```
sass/
|
|- settings/
|   |– colors               # Color values used throughout the application
|   |– options              # Font variables, Media Query definitions, and other fancy stuff
|
|– base/
|   |– reset                # Reset styles
|   |– print                # Print specific styles, although most will be inline with Sass
|   |– typography           # Base styles for headings, paragraphs, lists, global styles, etc.
|   |– forms                # Base styles for all form elements
|   |– keyframes            # CSS keyframes for CSS animations
|   |– cms-wordpress        # Styles used within the Wordpress Wysiwyg editor
|
|– helpers/
|   |– all                  # All of your helper files
|   |– media-queries        # Media query mixin
|   |– js-breakpoints       # Syncs up our CSS Media Queries to work with [MQ Sync](https://github.com/40Digits/jquery-mq-sync)
|   |– fonts                # Contains all your @imports, @font-face, and third-party fonts
|   |– symbols              # Contains all your custom icon font variables and mixins.
|   |– sprites              # Contains all your sprite variables and mixins.
|   |– extends              # Contains all your %extends and %placeholders. Also where you add your wysiwyg styles.
|   |– utilities            # Utilities to achieve faster & easier development
|   |- functions/
|   |   |– units            # Function to use em() and rem()
|   |- mixins/
|   |   |– all              # All your mixins files need to be imported here
|   |   |– keyframes        # Cross-browser mixin to help out with animations
|   |   |– placeholder      # Cross-browser mixin to help out with placeholders
|   |   |– modernizr        # Mixin for modernizr feature testing
|   |   |– z-index          # A tasty solution for managing all things z-index related
|   |   |– responsive-grid  # Starter grid system to get you started
|   |   |– rem              # Mixin for rem sizing.
|
|– layout/
|   |– main                 # Styles that apply to the main container of application
|   |– header               # Styles that apply to the header of application
|   |– footer               # Styles that apply to the footer of application
|   |– nav                  # Styles that apply to the navigation of application
|   |– sidebar              # Styles that apply to the sidebars of application
|
|- vendor/
|   |– all                  # Individual vendor css file need to me imported here
|
|– modules/
|   |- all                  # Individual modules that are re-usable throughout your application need to be imported here
|   |– browse-happy         # HTML5 BP "Browse Happy" message for outdated browsers
|
|– app/
|   |- all                  # Styles that apply to templates of your application
|
`– style-wysiwyg            # Extends Wysiwyg styles to the WP admin editor.
`– style                    # Your primary stylesheet.
```

***

##Recommended Usage

####base/

In [/base/](https://github.com/40Digits/gulp-starter/tree/master/_src/sass/base) you'll find all of your base styles: resets, typography, print, forms, etc.

####helpers/

The [/helpers/](https://github.com/40Digits/gulp-starter/tree/master/_src/sass/helpers) folder generally contains tools which help with formatting of your application. They either give you ways to sync with javascript, give you mixins, or utilities to [speed up dev process](https://github.com/40Digits/gulp-starter/blob/master/_src/sass/helpers/_utilities.scss). In most cases you won't be making many edits here, unless you are adding mixins and functions that are project specific. In that case, you would be making modifications and adding mixins to [/helpers/mixins/](https://github.com/40Digits/gulp-starter/tree/master/_src/sass/helpers/mixins). Please keep each mixin in its own file or group them accordingly.

| File            | Usage                                                  |
| :-------------- | :----------------------------------------------------- |
| fonts           | Define variables and font maps to use on site. [View guide](https://github.com/40Digits/gulp-starter/wiki/Sass#fonts)|
| js_breakpoints  | Syncs up Media Queries to work with [MQ Sync](https://github.com/40Digits/jquery-mq-sync) |
| media_queries   | Should not be edited as it contains the mixin necessary to make all of the media queries work. [View guide](https://github.com/40Digits/gulp-starter/wiki/Sass#media-queries)|
| extends         | Any and all %placeholders and %extends specific to your application should go in here. |
| utilities       | Default helper functions to speed up your dev process. |
| /mixins/*       | You should place all of your project/app specific mixins in here. |

**utilities.scss**

```
@include font-smoothing;
```
The body class comes with font-smoothing already applied. However, font-smoothing does not carry over to input fields and buttons. 
```
@extend %abs-center;
```
Absolute center an element, this only works if there is a width and height on element. For other ways to center, read [Centering in CSS: A Complete Guide](http://css-tricks.com/centering-css-complete-guide/)
```
@extend %visually-hidden;
```
Hide an element from the screen, but still keep it for screen readers. Very handy and recommended instead of utilizing text-indent method.
```
@include rgba(#000, .3);
```
Gives you a cross browser alpha channel background color. Mostly used for IE8.
```
@include opacity(.4);
```
Gives you a cross browser opacity that works in IE8 
```
@extend %bg-cover;
```
Gives you background-size:cover support in IE8
```
@extend %naked-list;
```
Sometimes you need a list without any formatting. Instead of resetting it on the base level, this is a much cleaner and safer approach to use when needed.
```
@extend %naked-button;
```
As with the list, this resets the `<button>` styles to bare bones. It's extremely handy for mobile devices as they tend to apply native UI styles. Looking at you iOS!

####layout/

The [/layout/](https://github.com/40Digits/gulp-starter/tree/master/_src/sass/layout) folder contains styles which are specific to the layout or skeleton structure of your application. In this case think footer, header, navigations, sidebars, and main content area.

####modules/

If you're not familiar with [SMACSS](http://smacss.com/), please take some time to review. With SMACSS, we aim to identify repeating visual patterns. Some of those patterns could be: paginations, tabs, banners, hero areas, or even wysiwyg styles. By coding for visual patterns, we drive away from a single page mentality.  Every module should aim to be completely independent of its context and should work within any layout container.

####app/

The [/app/](https://github.com/40Digits/gulp-starter/tree/master/_src/sass/app) folder contains all of your application styles. These styles vary anywhere from templates to pages. In order to keep consistency going, especially in Wordpress projects, please use the following prefix method:

| Prefix        | Usage                                                  |
| :------------ | :----------------------------------------------------- |
| page-         | pages                                                  |
| temp-         | template specific files                                |
| cpt-          | anything that is a custom post type                    |

####settings/

The [settings/](https://github.com/40Digits/gulp-starter/tree/master/_src/sass/settings) folder contains all your settings throughout the site. The most important file to take a look around would be the [options.scss](https://github.com/40Digits/gulp-starter/blob/master/_src/sass/settings/_options.scss) and make any adjustment necessary for your application.

The options.scss file also houses your media query settings. In here you will be able to define additional media queries which should be necessary for your project. You are welcome to make adjustment to the breakpoints already defined, but we highly recommend against editing the small, medium, and large breakpoints.

Our breakpoints are defined in a way that don't depend on devices specificity. Instead we see them scaling depending on the medium. This gives us room to define breakpoints that fit our application.

Please note that we utilize mobile-first in all of our development.

####vendor/

All [vendor/](https://github.com/40Digits/gulp-starter/tree/master/_src/sass/vendor) specific stylesheets should go into their own folder. The framework comes with a stripped down gravity-forms style guide for usage.

***
##em vs rem vs px + function & mixin() usage

For best practice on how to utilize which unit value, as well as on usage examples for `rem()` mixins and functions, see our wiki article [The One-Two on REM & EM Sizing](http://wiki.40digits.net/resources/the-one-two-on-rem-em-sizing/)

***

##Fonts

There are two files you will be working with. `/helpers/_fonts.scss` and `/helpers/_symbols.scss`.

For an in-depth guide on `@font-face` and fonts in general see wiki posts:
* [How to utilize @font-face Fonts](http://wiki.40digits.net/resources/how-to-utilize-font-face-fonts/)
* [How to create and utilize icon fonts with Fontello](http://wiki.40digits.net/resources/how-to-create-and-utilize-icon-fonts/)

#### fonts.scss

Depending on the font service utilized, some or all of the options would apply to the project. Generally speaking when using a service like fontsquirrel.com or fonts.com, you'll end up utilizing a `@font-face` font. 

Right underneath the `@font-face & @import` all of your font imports should be placed.

```scss
//---------------------------------
// @font-face & @import
//---------------------------------

@font-face {
  font-family: 'Font Family Name';
  src:url('assets/fonts/font-folder-name/font-file.eot');
  src:url('assets/fonts/font-folder-name/font-file.eot?#iefix') format('embedded-opentype'),
      url('assets/fonts/font-folder-name/font-file.woff') format('woff'),
      url('assets/fonts/font-folder-name/font-file.ttf') format('truetype');
  font-weight: 400;
}
```

When adding custom fonts, utilize these guidelines:

* Place all fonts into their own unique folder.
* If you need to, you can change the font-family name to something more readable. 

When using services such as Typekit or Google Fonts, you need not worry about font imports. However, you should define variables and or placeholders to use fonts easier.

**Font Options**
```scss
// Variables best utilized for font services without family grouping.
$font-regular: 'Regular Font Family Name', sans-serif;
$font-light: 'Light Font Family Name', sans-serif;
$font-bold: 'Bold Font Family Name', sans-serif;

// Variables best utilized for font services with family grouping.
$font-name-one: 'Font Name One', sans-serif;
$font-font-two: 'Font Name Two', sans-serif;
```

Depending on the font service, some of the font family names will be grouped and some not. For the most part, Google Fons and Typekit will have font family grouping, Fonts.com has the option as well, but it tends to be a bit buggy. 

So when using Fonts.com, you would define your font variables based off of the the style. The reason being so that Fonts.com uses an unique font family names for each font style. Instead of writing all of them out, you can assign them to a variable.

If font family grouping is present, you want to use the later. Assign each font family name to a font variable. 

Some examples:
```scss
// Without family grouping
$proxima-black: 'Proxima N W15 Black', sans-serif;
$proxima-bold: 'Proxima N W15 Bold', sans-serif;
$proxima-light: 'Proxima N W15 Light', sans-serif;
$proxima-regular: 'Proxima N W15 Reg', sans-serif;
$proxima-semibold: 'Proxima N W15 Smbd', sans-serif;

// With family grouping
$font-nexa: 'Nexa W01', sans-serif;
$font-helvetica: 'Helvetica Neue', sans-serif;
```

**Font List Map**
```scss
// Font List Map
$fonts: (
  fontone: (
    regular: $font-regular,
    light: $font-light,
    bold: $font-bold
  ),
  fonttwo: (
    regular: $font-regular,
    light: $font-light,
    bold: $font-bold
  )
);
```
The font list map is best used with fonts that do not have family groupings. It's an array of fonts, and we define the font name as well as their weights.

A working example based off of our proxima font would look something like this;

```scss
// Font List Map
$fonts: (
  proxima: (
    light: $proxima-light,
    regular: $proxima-regular,
    sembibold: $proxima-semibold,
    bold: $proxima-bold,
    black: $proxima-black,
  ),
  helvetica: (
    regular: $helvetica-regular,
    light: $helvetica-light,
    bold: $helvetica-bold
  )
);
```

And to pull a font, you would use the following.

```scss
.class-one {
  font-family: setfont(proxima)
}
.class-two {
  font-family: setfont(proxima, light)
}
```

By default if you only use the name, it will default to the regular style. If you add a second variable, it should reflect the weight that you assigned in your the font list map.

**Font Mixin**

An alternative to the function, you could utilize a mixin to pull in the family and any weights associated with it. 
```scss
// Font Mixin
@mixin setfont($family: sans-serif, $weight: normal) {
  // Default Font Stack
  @if $family == "default" {
    font-family: Arial, "Helvetica Neue", Helvetica, sans-serif;
  }
  // Font One
  @if $family == "font-one" {
    font-family: $font-name-one;
  }
  // Font Two
  @if $family == "font-two" {
    font-family: $font-name-two;
  }
  font-weight: $weight;
}
```

Mixin usage:

```scss
.class-one {
  @include setfont(font-one);
}
.class-two {
  @include setfont(font-two, 500);
}
```

You should note that with family grouping, you will be using the same font family name, but instead you will be assigning a weight to associate the correct font. 

***

##Media Queries

To adjust the current breakpoints, edit under `/settings/_options.scss`. We highly recommend you keep them as is, but no project is the same, and new breakpoints will be needed.

```scss
// Max Tablet Device Width
$mq-tablet-landscape: em(1280px);

// MQ Variables
$mq-mini:           480px;
$mq-small:          600px;
$mq-medium:         768px;
$mq-large:          960px;
$mq-xlarge:         1220px;
$mq-xxlarge:        1440px;
$mq-xxxlarge:       1640px;

// Media Query - min-width
$mq-min-mini:       em($mq-mini);
$mq-min-small:      em($mq-small);
$mq-min-medium:     em($mq-medium);
$mq-min-large:      em($mq-large);
$mq-min-xlarge:     em($mq-xlarge);
$mq-min-xxlarge:    em($mq-xxlarge);
$mq-min-xxxlarge:   em($mq-xxxlarge);

// Media Query - max-width
$mq-max-tiny:       em($mq-mini - 1px);
$mq-max-mini:       em($mq-small - 1px);
$mq-max-small:      em($mq-medium - 1px);
$mq-max-medium:     em($mq-large - 1px);
$mq-max-large:      em($mq-xlarge - 1px);
$mq-max-xlarge:     em($mq-xxlarge - 1px);
$mq-max-xxlarge:    em($mq-xxxlarge - 1px);

// Media Query List Map
$mq: (
  'mini'          : ( min-width: $mq-min-mini ),
  'small'         : ( min-width: $mq-min-small ),
  'medium'        : ( min-width: $mq-min-medium ),
  'large'         : ( min-width: $mq-min-large ),
  'xlarge'        : ( min-width: $mq-min-xlarge ),
  'xxlarge'       : ( min-width: $mq-min-xxlarge ),
  'xxxlarge'      : ( min-width: $mq-min-xxxlarge ),

  'max-tiny'      : ( max-width: $mq-max-tiny ),
  'max-mini'      : ( max-width: $mq-max-mini ),
  'max-small'     : ( max-width: $mq-max-small ),
  'max-medium'    : ( max-width: $mq-max-medium ),
  'max-large'     : ( max-width: $mq-max-large ),
  'max-xlarge'    : ( max-width: $mq-max-xlarge ),
  'max-xxlarge'   : ( max-width: $mq-max-xxlarge ),

  'print'         : ( print ),
  'tab-port'      : ( screen and (min-device-width: $mq-min-medium) and (max-device-width: $mq-max-medium) and (orientation: portrait) ),
  'tab-land'      : ( screen and (min-device-width: $mq-min-medium) and (max-device-width: $mq-tablet-landscape) and (orientation: landscape) )
);
```

To use a media query:

```scss
@include mq(medium) {
  // styles that get added to a medium breakpoint
}
@include mq(large) {
  // styles that get added to a large breakpoint
}
@include mq(max-medium) {
  // styles that get added from large breakpoint down
}

// In this example, we are starting off with a red font color and a font-size of 10px.
// Once we hit the medium breakpoint, the font-size changes to 15px.
// When we view this style in print mode, the color is changed to black.
.style {
  color: red;
  font-size: em(10);
  @include mq(medium) {
    font-size: em(15);
  }
  @include mq(print) {
    color: #000;
  }
}
```

To add a new media query breakpoint:

```scss
// Inside $mq list map, define any additional breakpoints at the end.
$mq: (
  // existing media queries
  'custom-mq'       : ( (min-width: 500px) and (max-width: 600px) )
);
```

**Media Query - Sublime Snippet** - [Guide on adding snippets to Sublime](http://www.granneman.com/webdev/editors/sublime-text/top-features-of-sublime-text/quickly-insert-text-and-code-with-sublime-text-snippets/).

```
<snippet>
  <content><![CDATA[
@include mq(${1}) {
  ${2}
}
]]></content>
  <tabTrigger>mq</tabTrigger>
</snippet>
```
Simply type `mq` followed by Tab. This will produce the snippet necessary. Follow up with couple more Tabs to fill in the correct settings.

**Custom Media Query Values**

At times you just need a breakpoint value without having to add it to the list map. The reason we have a list of breakpoints is to keep our development concise and not to overuse breakpoint values. However, there are times that you will need a specific breakpoint to make an element fit. 

To overcome that, you now can use pixel values inside the media query mixin.

```scss
.class-two {
  color: red;
  @include mq(650px) {
    // your styles
    // min-width media query
  }
}
.class-one {
  color: blue;
  @include mq(650px, max) {
    // your styles
    // max-width media query
  }
}
```
By adding max to your mixin, it will produce a max-width media query. Please not that it will subtract one pixel, so from that 650px, it will be 649px and down that your styles will be produced.

All of 40D development is mobile-first, which means we will practice it for custom media queries as well.

***

##Colors

With the influx of color usage with designers, it's at times best to organize your colors by tone. In the past we've run into concerns where we would name colors by obscure names or we would have 5 different variations of light, lighter, dark ... etc.

The updated format looks something like this. As with fonts, we are utilizing a list map.

```scss
// Color Map
$colors: (
  black: (
    base: #888,
    light: #222,
    medium: #555,
    dark: #777
  ),
  teal: (
    base: #139397,
    light: #33afb3,
    dark: #264d4e
  )
);
```

To use a color:

```scss
.class-one {
  color: setcolor(black)
}
.class-two {
  color: setcolor(black, light)
}
```
By default, if you only use the color name, it will default to the base color. Otherwise it will pull in the tone that you were looking for. 
***

##Styleguide

####General Rules
* When possible, avoid using ID's, use classes as much as possible.
* Don't over-qualify selectors.
* Don't get crazy with nesting of rules.
* Media queries belong right after pseudo-classes.
  - Min-Width - smallest to largest
  - Max-Width - largest to smallest
* Use auto prefixer, check for settings in the gruntfile.js
* Break into as many small files as it makes sense:
  - Produces easier to maintain styles.
  - Easier to find rules.
* Be generous with comments and as descriptive as possible.

####Properties
* CSS rules should be comma separated and reside on new lines.
* Order of CSS properties:
  - Positioning
  - Display & Box Model
  - Color
  - Text
  - Transform
  - Animations
  - Z-index
* Order of Sass extends and properties:
  - @extend(s)
  - @include(s)
  - "regular" styles
* Nest all pseduo-classes directly beneath base properties and values.
* Use z-index scale found in utilities.scss

####Naming Conventions
* Classes and IDs are lowercase with words separated by a dash.
* Variablize all colors, numbers, etc.
  - $color-blue
  - $color-azure
  - $color-purple
* Images
  - Image file names are lowercase with words separated by a dash.
  - Image file names are prefixed with their usage.
    - icon-home.png
    - bg-home.png
    - hero-about.png
* .js- prefixed class names for elements relying upon javascript
* .is- prefixed class names for stateful classes
  - .is-active
  - .is-enabled

####Style Scoping
All of your styles should be reusing general component level styles defined below. Page level name-spaces however can be helpful for overriding generic components in very specific contexts.

Page level overrides should be minimal and under a single page level class nest.

Component level name-spacing:

* nav
* nav-bar
* header-global
* header-about
* section-hero
* section-welcome
* module-wysiwyg
* module-accordion

####Comments
Use comments to separate logical groups of styles within a document. This also allows us to convert from .scss <-> .sass without any hiccups. To get uniforminity with comments, please use the following three.

* The top level of your sass file should contain the name in all uppercase
* Inside your sass file, divide sections up with a comment header
* And for single properties, use //

```
//=================================
// GLOBAL STYLES
//=================================

//---------------------------------
// Section Comment Header
//---------------------------------

// Property comments
```