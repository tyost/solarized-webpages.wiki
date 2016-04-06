Ideas for future improvement:

* Fix getUrl function to work in Tampermonkey (Chrome).
* Add alternate configuration page URL that works in Tampermonkey (Chrome).
* Rewrite in multiple TypeScript files and compile to a single JavaScript file.
* Fix what is causing equations to distort on Wikipedia.
  Example: https://en.wikipedia.org/wiki/Color_difference.
* Unmark elements that no longer need a particular data attribute during
  the re-marking process.
* Make disabled elements stand out somehow.
* Fix whatever bug in increaseAllSpecificity caused "html body" to fail while
  just "body" worked.
* CSS Pseudo-elements do not have their backgrounds adjusted currently.
  Can we include them in our search for elements with background colors and
  set a new data attribute with a value of a list of pseudo-elements with
  backgrounds?
* Change button text color?
* Process bright images. For example, images with a significant amount
  of surrounding background color in them (often white) could have that
  color replaced by the new surrounding Solarized background color.
* Identify elements that are specially distinguished
  and use alternate base backgrounds or font colors
  where appropriate (e.g. bordered elements, special
  backgrounds). An example is red wiki links indicate
  a page has not been created yet. Some sort of nearest-color-neighbor
  algorithm might be appropriate.
* Elements that fail a color contrast test against
  their backgrounds should be adjusted.
  Images may need recolored.
* Placeholder attribute text should not show the same as normal text.
* Setting to compensate for changes in screen color
  temperature (e.g. f.lux).
* The following may be scope creep, and should probably be implemented as
  a separate script. Syntax highlighting for common parts of speech:
    * Common English verbs (e.g. is, was, were)
    * Common prepositions (e.g. to, with)
    * Common conjunctions (e.g. and, or, but)
    * Articles (e.g. a, an, the) - they should be de-emphasized?
    * Common English phrases (e.g. not only / but also)