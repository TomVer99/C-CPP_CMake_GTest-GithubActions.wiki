## README

### Badges

At the top of the README, a couple of so-called badges are provided. These badges are meant to give people visiting your repository an idea of the status of your repository.

Here is an exact copy of the badges included in the template:

![Release](https://img.shields.io/github/v/release/TomVer99/C-CPP_CMake_GTest-GithubActions?label=Release&style=flat-square)

![Maintained](https://img.shields.io/maintenance/yes/2022?label=Maintained&style=flat-square)
![Issues](https://img.shields.io/github/issues-raw/TomVer99/C-CPP_CMake_GTest-GithubActions?label=Issues&style=flat-square)
[![Build](https://img.shields.io/endpoint.svg?url=https%3A%2F%2Factions-badge.atrox.dev%2Fatrox%2Fsync-dotenv%2Fbadge&label=Build&style=flat-square)](https://actions-badge.atrox.dev/TomVer99/repoName/Build)
[![Test](https://img.shields.io/endpoint.svg?url=https%3A%2F%2Factions-badge.atrox.dev%2Fatrox%2Fsync-dotenv%2Fbadge&label=Test&style=flat-square)](https://actions-badge.atrox.dev/TomVer99/C-CPP_CMake_GTest-GithubActions/Test)

![license](https://img.shields.io/github/license/TomVer99/C-CPP_CMake_GTest-GithubActions?color=blue&label=License&style=flat-square)

#### Editing badges

If you decide to keep the exact same badges in your repo, you will need to edit them to make sure they represent *your* repo. Each badge (except for the `Maintained` badge) uses a link to your repo.

For example the `Release` badge:

```markdown
![Release](https://img.shields.io/github/v/release/TomVer99/C-CPP_CMake_GTest-GithubActions?label=Release&style=flat-square)
```

As you can see, the link contains the following part `TomVer99/C-CPP_CMake_GTest-GithubActions`. Each badge has this.

The `Maintained` badge is different, however. This badge does not look at your repo, but uses a set value you provide in the link.

```markdown
![Maintained](https://img.shields.io/maintenance/yes/2022?label=Maintained&style=flat-square)
```

The part that determines what it displayed is this: `yes/2022`. The year means that the repo is / will be maintained up to that year. The yes is the current status (up until the year noted). Meaning that if it is currently 2022, but you stopped maintaining the repo in the winter of that year, you can set it to no and it will display that it is no longer maintained.

Be mindful of not creating confusing badges like this one:

![Maintained](https://img.shields.io/maintenance/no/9999?label=Maintained&style=flat-square)

#### Adding badges

Not everyone may want to use the badges provided in the template README. If this is the case you can use [this site](https://shields.io/) to generate new badges or use your own method.

## LICENSE

The license provided in the template may not fit the need of your project. In this case, you can always change it to a different license or remove the file entirely.

The license provided (MIT):

| Permissions | Limitations | Conditions |
|-------------|-------------|------------|
|✔️ Commercial use | ❌ Liability | :information_source: License and copyright notice |
|✔️ Modification | ❌ Warranty | |
|✔️ Distribution | | |
|✔️ Private use | | |

If **anything** is not clear about the license, please look up your question using a reputable source.

## CI

CI files are used for GitHub actions. These allow for automated testing.

This template provides 2 files, each having its own use. You can edit/remove either of them if you want to.

Both of these files are located in `PROJECT_FOLDER/.github/workflows/`.

### CI.yml

This file builds the project and runs tests in 2 different ways on 2 different platforms.

It builds and runs tests on both Debug and Release builds, and does this on both Windows and Linux.

If your project is only supposed to support one platform, you should delete that platform from the file. You can identify on what platform an action runs by checking the `runs-on` variable.

```yml
  build_debug_and_test_linux:

    [...]

    runs-on: ubuntu-latest
```

```yml
  build_debug_and_test_windows:

    [...]

    runs-on: windows-latest
```

### Code-Hygiene.yml

This file does not run any code, but it checks if the files end with an empty new line. If you do not wish to have this check run, you can remove this file and the `.linelint.yml` file located in the main repo folder.

Rules on what to check for and what to ignore are defined in `.linelint.yml`. Currently, the following files/folder are *excluded* from checks.

* README.md
* .gitignore
* LICENSE
* ./build/*

### Misc

#### Triggers

Each workflow file starts a run based on the triggers listed. The template workflow have 3 triggers:

```yml
push:
    branches: [ "main" ]
```

```yml
pull_request:
    branches: [ "main" ]
```

```yml
workflow_dispatch:
```

The first two are simple, these two triggers are triggered on push events to the main branch and pull requests on the main branch.

The third one has a bit more complexity to it. This trigger allows for a workflow to be manually started. This trigger is not set up exactly the same across the two files, but the basics are the same.

Under the `workflow_dispatch` there is the field `inputs`. Under this field, all the inputs are located that are displayed to the user starting a new run.

In the CI.yml file the following fields are given:

* text input for the reason/run name
* check box for if the user wants to build on Linux using debug configuration
* check box for if the user wants to build on Linux using release configuration
* check box for if the user wants to build on Windows using debug configuration
* check box for if the user wants to build on Windows using release configuration

In each field there are attributes for the default value and if it is a required field. For example the first check box:

```yml
debug_linux:
  description: 'Build and test on Linux using debug configuration'
  required: true
  type: boolean
  default: true
```

The name of the checkbox is the `description`, the `type` tells GitHub it is a checkbox, `required` tells GitHub the field is required and `default` tell GitHub it is selected by default.

#### Conditional run

As you might have noticed, in the manual trigger there are checkboxes for the user to select on which platform/config he wants to execute the run. To make sure these checkboxes have an actual impact an if statement has to be present in every job. Lets take the `build_debug_and_test_linux` job as an example.

The first line after the job is defined, an if statement is present.

```yml
    if: ${{ (github.event_name != 'workflow_dispatch') || (github.event.inputs.debug_linux == 'true') }}
```

This if statement first checks if the run is a manually triggered one. It does this with `(github.event_name != 'workflow_dispatch')`. After this, an `or` operator is present (`||`). After this `or` operator, it checks if the manual input of the name `debug_linux` is true.

If either one of these is true (it is *not* a manual run OR the `debug_linux` input is true) the job runs.

## .gitignore

A template .gitignore is provided in the template for C/C++ projects. However, this file may not be suitable for your project. If you need certain files to be tracked that are included in the file, remove them as you see fit. The same goes for files that you do not want to be tracked.
