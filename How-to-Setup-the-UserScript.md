### Loading a UserScript automatically

A UserScript can be automatically loaded on a set page.

There are various browser extension that can be used to load such script,
the most popular one being TamperMonkey:
![TamperMonkey example](resx/TamperMonkey.png)

### The Automation-UserScript.js script

The [Automation-UserScript.js](../../blob/dev/Automation-UserScript.js) file is automatically
loading the most recent version of the script collection.

This script is configured to run automatically on https://www.pokeclicker.com

If you do not want the latest update, the `releaseLabel` value can be set to either a tag or a commit sha1.
