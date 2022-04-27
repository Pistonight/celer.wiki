## Introduction
**The new version is not yet release. It will be released on 04-28-2022. Do not make the changes to your doc until then.**

For a more consistent styling and better support for adding new features in the future, we are rolling out a new version of the route script and deprecating the old version. If you see a deprecation warning in the app, follow this guide to make sure your route won't be broken by changes in the future.

## Changes
- `Project` and `Route` are reserved properties. They are now renamed to `_project` and `_route`. Furthermore, user-defined modules are now not allowed to start with `_` (e.g. `MyModule` is legal but not `_MyModule`). This is to prevent new reserved properties breaking existing docs. 
- The five metadata properties: `Name`, `Authors`, `Description`, `Url` and `Version` are now lowercase.

## Migrate
Follow these steps to migrate to the new version
1. Change `Project` and `Route` properties to `_project` and `_route`
2. Change `Name`, `Authors`, `Description`, `Url` and `Version` under `_project` to `name`, `authors`, `description`, `url` and `version`
3. If you have any module that starts with `_`, rename it so it doesn't start with `_`. (Make sure it doesn't conflict with another module name)
4. Reload the route in the web app. The warnings should disappear.

## Example
Before:
```yaml
Project:
  Authors:
    - iTNTPiston
  Description: "My awesome route"
  name: "Awesome%"
  url: ""
  version: 0.1.0
Route:
  - __use__ _Banner
  - Hello World:
      - My first line

_Banner: (==) Welcome to celer!
```
After:
```yaml
_project:
  authors:
    - iTNTPiston
  description: "My awesome route"
  name: "Awesome%"
  url: ""
  version: 0.1.0
_route:
  - __use__ Banner
  - Hello World:
      - My first line

Banner: (==) Welcome to celer!
```