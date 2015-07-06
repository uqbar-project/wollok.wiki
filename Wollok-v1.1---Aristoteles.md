# New Features

## Internationalisation

Support for UI internationalisation. By default wollok supports english and spanish languages. More languages could be added in the future.

// TODO: image

## Settings for Validations and Severity

Almost all language validations can be configured now, either defining them from the workspace-wide preferences or overriding that for specific projects.

For each validation you can define the severity.

![Validations Screenshot](https://cloud.githubusercontent.com/assets/4428120/8398171/17dba46c-1dbb-11e5-94a3-eab5d97a07bd.png)

# New Static Checks #

### Wrong usage of 'if' statement for computing a boolean value ###

There is a new static check for wrong usages of the if statement.
When you use the 'if' just for evaluating into a boolean value, then the check will fail.

![Screenshot](https://cloud.githubusercontent.com/assets/4428120/8521919/426df91e-23bf-11e5-9598-95866221a7e5.png)

### No further expressions after a return ###

![screenshot](https://cloud.githubusercontent.com/assets/4428120/8524669/fce33576-23d2-11e5-848c-30e65eca0ae4.png)

## Filtering elements in the Package Explorer View

// TODO: image

## New Wollok SDK (WDK) for lightweight and headless usage

// TODO

## Bugfixes

* [#149: Remove Filtering from console](https://github.com/uqbar-project/wollok/issues/149)