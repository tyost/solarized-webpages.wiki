Ideas for future improvement:

## Architecture

* Rewrite in multiple TypeScript files and compile to a single JavaScript file.

## Backgrounds

* Horizontal rule (hr) elements are made invisible on some websites?
* getPropertyCSSValue() may be deprecated. Do we have a replacement?
  See: https://developer.mozilla.org/en-US/docs/Web/API/CSSStyleDeclaration
* CSS Pseudo-elements do not have their backgrounds adjusted currently.
  Can we include them in our search for elements with background colors and
  set a new data attribute with a value of a list of pseudo-elements with
  backgrounds?
* Unmark elements that no longer need a particular data attribute during
  the re-marking process.

## Bugs (uncategorized)

* Fix whatever bug in increaseAllSpecificity caused "html body" to fail while
  just "body" worked.
* Fix what is causing equations to distort on Wikipedia.
  Example: https://en.wikipedia.org/wiki/Color_difference.

## Configuration

* Add alternate configuration page URL that works in Tampermonkey (Chrome).
  For example: chrome://settings/solarized-config
* Setting to compensate for changes in screen color
  temperature (e.g. f.lux).

## Contrast

* Elements that fail a color contrast test against
  their backgrounds should be adjusted.
  Images may need recolored.
* The text cursor sometimes blends in with the background color.

## Highlights

* Highlight elements with focus (probably a box-shadow set to a highlight color).
* Make disabled elements stand out somehow.
* Placeholder attribute text should not show the same as normal text.
* Identify elements that are specially distinguished
  and use alternate base backgrounds or font colors
  where appropriate (e.g. bordered elements, special
  backgrounds). An example is red wiki links indicate
  a page has not been created yet. Some sort of nearest-color-neighbor
  algorithm might be appropriate.
* Change button text color?
* The following may be scope creep, and should probably be implemented as
  a separate script. Syntax highlighting for common parts of speech:
    * Common English verbs (e.g. is, was, were)
    * Common prepositions (e.g. to, with)
    * Common conjunctions (e.g. and, or, but)
    * Articles (e.g. a, an, the) - they should be de-emphasized?
    * Common English phrases (e.g. not only / but also)

## Images

* Process bright images. For example, images with a significant amount
  of surrounding background color in them (often white) could have that
  color replaced by the new surrounding Solarized background color.