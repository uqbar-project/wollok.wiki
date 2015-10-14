# Wollok v1.3.0 "Copernicus" - Release Notes

## Checks / Validations

### Check messages to Well-Known Objects

Similar to what the checker does to messages sent to "this", now it also validates messages to well-known objects (named objects, those defined with 'object x { ... }'

<img width="278" alt="screen shot 2015-10-13 at 22 29 13" src="https://cloud.githubusercontent.com/assets/4428120/10472727/35af516c-71fa-11e5-94be-c8d504fc2624.png">

## Quick-Fixes

### Create method on Well-Known Object in it doesn't exist

For the new check of messages to WKO we provide a quick fix to create a new method.
It currently only works for objects defined in the same file.

<img width="240" alt="screen shot 2015-10-13 at 22 34 43" src="https://cloud.githubusercontent.com/assets/4428120/10472916/8b0155a0-71fc-11e5-939e-38bec8fa8a9e.png">
