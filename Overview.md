Welcome to the jangaroo-libs wiki!

Jangaroo comes with a set of libraries that

* provide ActionScript APIs for existing browser-APIs or third-party JavaScript frameworks or

* re-implement ActionScript 3 APIs like Flash 9 to run in the browser.

# jangaroo-browser

Browser DOM and BOM (Browser Object Model) APIs. We have moved the AS3 counterparts of top-level JavaScript classes into package ```js``` to avoid ambiguities in case of name clashes (prominent example: flash.events.Event versus js.Event).
The entry point is the global variable ```window``` of type ```js.Window```.

# xmlhttprequest

This cross-browser JavaScript Ajax API applies many workarounds to allow consistent usage of ```XMLHttpRequest```. 

# jooflash

# jooflexframework

# joounit

FlexUnit 0.9, ported to Jangaroo (not much changed) plus a text XML runner to feed.

# Ext JS

## ext-js

Ext JS 3.2.1

## ext-as

AS3 API for Ext JS 3.2.1

## ext-core

Ext Core 3.0

# ckeditor

CKEditor 3.4