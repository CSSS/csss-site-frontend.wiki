# Main Site
When working on the main site, utilize the Angular CLI as much as possible. This is to ensure your code is scaffolded properly.

## File naming conventions
Files names should be kebab-case. Sass files should be prepended with an underscore (`_`).

## Angular quick reference
This mini-guide explains the workflow and commands you'll use to contribute to the main site. If you want to know more about what these commands do the [Angular docs](https://angular.dev/cli/generate) are a great reference for this section. The basic building blocks of Angular are components, services and directives. You can use the Angular CLI to generate these files in the current directory you're in.
```shell
ng g[enerate] component/service/directive # the [enerate] part is optional, so `ng g component` generates a new component
```
* Adding `-h` will print out the help instructions.
* Adding `--dry-run` will tell you what files it will create/edit, but not do it.
```
ng generate component <name> --dry-run
```

For example, if you're working on a new component, you would do:
```shell
cd src/<path/to/parent/folder> my-component # Make sure you're in the parent folder that you want to generate the component in
ng g[enerate] c[omponent] my # The `ng g c` is equivalent to `ng generate component`
```
This will generate the classic trio and a test file inside the folder `src/<path/to/parent/folder>/my-component/`
* `my-component.component.html` Template (HTML)
* `my-component.component.scss` Stylesheet (CSS)
* `my-component.component.ts` Controller (TypeScript)
* `my-component.component.spec.ts` Test file

Now you can import this component into other components.

# Static Sites
Depending on what you're doing, you'll most likely be creating a trio of HTML/CSS/JavaScript files and placing them in `public/<feature>`. Read the feature specification/issue to figure out what needs to be done and if there is any confusion just ask!


