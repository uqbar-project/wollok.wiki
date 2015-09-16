# Language #

## Named Objects can now inherit from classes


## New Checks

### Check Overriding method return compliance
There's a new static check for validating that an method which overrides another one, has a compatible semantic in terms of returning a value.
This means that, if the original method was returning a value, the overriding one MUST also return a value. And the opposite.

![wollok-checkoverridereturn](https://cloud.githubusercontent.com/assets/4428120/9914609/07ab054e-5c89-11e5-9b6a-cca0e07f525e.png)

# Milestone
* [Issues](https://github.com/uqbar-project/wollok/milestones/Wollok%20v1.2)