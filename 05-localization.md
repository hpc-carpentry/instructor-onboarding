---
title: "Customize the lesson material"
teaching: 15 # teaching time in minutes # FIXME
exercises: 10 # exercise time in minutes # FIXME
---

:::::::::::::::::::::::::::::::::::::: questions 

- Why might an instructor customize the lesson materials?
- How can configuration variables and snippets be used to adapt a lesson?
- What practices help keep customizations maintainable?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Explain when and why lesson customization is appropriate.
- Distinguish between configuration variables and snippet-based customization.
- Create a customization directory and configure it for lesson builds.
- Customize lesson content using configuration variables and snippets.
- Apply practices that minimize maintenance overhead and preserve the core curriculum.

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::: caution

The customization framework is **not intended for introducing substantial changes or additions to the course content**.
Before making a customization, consider whether it helps learners **understand the material and reduces unnecessary cognitive load during and after the workshop**.

:::::::::::::::::

## Understanding the customization framework

The [Using High-Performance Computing Systems][hpc-intro] lesson build on the standard [Carpentries Workbench][carpentries-workbench] infrastructure and provides a customization framework based on two components: a **base template** and a **customization template**.
Each template is a directory containing configuration files and customized lesson content that are used by the build process when rendering the lesson material.

The customization framework supports two approaches:

1. **Configuration variables:** Override values used throughout the lesson episodes, such as hostnames, commands, arguments, and URLs.
2. **Snippets:** Replace selected content blocks with R Markdown files containing material specific to your HPC environment.

The **base template** provides the default configuration *variables* and *snippets* used throughout the lesson.
The **customization template** can selectively override these defaults without requiring changes to the original files.
The repository already includes `HPCC_MagicCastle_slurm` as its base template.
You therefore only need to create a customization template for your local HPC environment.

## Creating a customization directory

The customization templates are located in the `episodes/files/customization/` directory.
This directory contains two examples:

1. `HPCC_MagicCastle_slurm`: the HPC Carpentry **base template** and
2. `Ghastly_Mistakes`, an **example customization template**.

We recommend using `HPCC_MagicCastle_slurm` as a guide for your customization/configuration.
It provides the default configuration for a cloud-based HPC cluster deployed using Magic Castle and the Slurm scheduler.
The `Ghastly_Mistakes/` directory provides an example of how customization values can differ from those in the base template.
You can inspect it to understand how configuration variables and snippets are organized.

To start your first customization, create a new subdirectory for the configuration and snippets.

```sh
$ cd episodes/files/customization
$ mkdir YourCustomizationDirectory
$ cd YourCustomizationDirectory
```

Create a configuration file `_config_options.yml` inside your customization directory.

```sh
$ nano _config_options.yml
```

The `snippets` option identifies the directory containing your customized snippet files.
Set it to the name of your customization directory:

```yaml
snippets: "YourCustomizationDirectory"
```

Create an empty `snippets` directory.
You will populate it with customized snippets as needed.

```sh
# in YourCustomizationDirectory...
$ mkdir snippets
```

## Enabling customization during lesson builds

The lesson build process uses the `WORKBENCH_OVERLAY_CUSTOMIZATION` environment variable to locate the customization configuration. Set this variable before building the lesson so that the customization is applied during rendering.

### Local builds

For a local build, set the environment variable in the terminal session from which you launch the lesson build.
If you use an IDE, ensure that the R session inherits this environment variable.

```sh
# Use either of the following options
$ export WORKBENCH_OVERLAY_CUSTOMIZATION=/full/path/to/episodes/files/customization/YourCustomizationDirectory/_config_options.yml
# or
$ export WORKBENCH_OVERLAY_CUSTOMIZATION=YourCustomizationDirectory
```

:::::::::: callout

Currently, the standard build process does not recognize changes in the customization configuration or the snippets. To get a clean build after changing anything in the customization, you need to **reset the site** by calling `sandpaper::reset_site()` and **trigger the build** with `sandpaper::build_lesson()`.

```sh
$ R -e "sandpaper::reset_site();sandpaper::build_lesson()"
```

::::::::::::::::::

### On GitHub

In your GitHub repository, open *Settings* and navigate to *Secrets and variables &rarr; Actions*.
Select the *Variables* tab and create a repository variable named `WORKBENCH_OVERLAY_CUSTOMIZATION`.

![GitHub repository settings showing the Actions variable configuration](fig/hpc-intro_actions_variables_overview.png){alt="GitHub repository settings showing the Actions variable configuration"}

There you set `WORKBENCH_OVERLAY_CUSTOMIZATION`.
Use either of the following options `YourCustomizationDirectory` or `/full/path/to/episodes/files/customization/YourCustomizationDirectory/_config_options.yml`.

![GitHub interface for creating a new repository variable](fig/hpc-intro_actions_new_repository_variable.png){alt="GitHub interface for creating a new repository variable"}

The GitHub Actions workflow makes this repository variable available during the lesson build.

## Customizing configuration variables

You can override individual configuration variables in your customization's `_config_options.yml` file.
There is no need to redefine the entire configuration: include only the values that differ from the base template.

For example, suppose your cluster uses `login.YourCustomization.org` as its login-node hostname.
Override the `remote.login` (referred to with `config$remote$login` in the lesson source) setting as follows by adding the following to your `_config_options.yml`:

```yaml
remote:
  login: "login.YourCustomization.org"
```

::: callout

Configuration variables are hierarchical.
When overriding a nested variable, preserve its parent structure as shown above (e.g. `login` within `remote`)

:::::::::::

## Customizing lesson snippets

The base template contains snippets that can be selectively overridden.
To inspect the available snippets, navigate to the base template's `snippets` directory and list its files:

```sh
# From the root of the lesson repository
$ cd episodes/files/customization/HPCC_MagicCastle_slurm/snippets
$ find . -type f
```

```output
./cluster/queue-info.Rmd
./cluster/specific-node-info.Rmd
./modules/available-modules.Rmd
./modules/module-load-python.Rmd
./modules/software-dependencies.Rmd
./modules/missing-python.Rmd
./modules/python-executable-dir.Rmd
./parallel/one-task.Rmd
./parallel/eight-tasks.Rmd
./parallel/four-tasks.Rmd
./resources/account-history.Rmd
./scheduler/basic-job-script.Rmd
./scheduler/basic-job-status.Rmd
./scheduler/job-with-name-status.Rmd
./scheduler/option-flags-list.Rmd
./scheduler/print-sched-variables.Rmd
./scheduler/runtime-exceeded-job.Rmd
./scheduler/runtime-exceeded-output.Rmd
./scheduler/terminate-job-begin.Rmd
./scheduler/terminate-job-cancel.Rmd
./scheduler/terminate-multiple-jobs.Rmd
./scheduler/using-nodes-interactively.Rmd
./array/job_array_amdahl.Rmd
./array/job_single_amdahl.Rmd
```

The files in `HPCC_MagicCastle_slurm` will always remain the reference customization in the repository.
Snippets are organized into subdirectories according to the lesson sections in which they are used.
The relative path and filename of a customization must match the corresponding snippet in the base template.

Many snippets can contain, for example command outputs.
When adapting these snippets, run the corresponding commands on your target HPC system and use the resulting output to create representative examples.

Create the files (and subdirectories) for the snippets that you want to override.
For example, suppose you want to customize [the output displayed after submitting a batch job with `sbatch` for the `scheduler` episode](https://hpc-carpentry.github.io/hpc-intro/13-scheduler.html#running-a-batch-job) ([page source](https://github.com/hpc-carpentry/hpc-intro/blob/main/episodes/13-scheduler.Rmd)).
The corresponding snippet in the scheduler episode is `scheduler/basic-job-script.Rmd`.
To override a snippet, recreate its directory structure inside your customization directory, `YourCustomizationDirectory`:

```sh
# From the root of the lesson repository
$ cd episodes/files/customization/YourCustomizationDirectory

# Create the directory for the customized snippet
$ mkdir -p snippets/scheduler

$ cd snippets/scheduler
```

Then create the customized snippet:

```sh
$ nano basic-job-script.Rmd
```

Add the customized content to the file. For example:

````markdown
```output
Submitted batch job 12345
```
````

This snippet will now be used in your lesson instead of the default from the `HPCC_MagicCastle_slurm` configuration.

When we have finished, our `episodes/files/customization/YourCustomizationDirectory/` directory has the following contents:

```output
YourCustomizationDirectory
├── _config_options.yml
└── snippets
    └── scheduler
        └── basic-job-script.Rmd
```

Contents of `_config_options.yml`:

```yaml
snippets: "YourCustomizationDirectory"
remote:
  login: "login.YourCustomization.org"
```

Contents of `snippets/scheduler/basic-job-script.Rmd`:

````markdown
```output
Submitted batch job 12345
```
````

During the build, the customized snippet replaces the corresponding file from the base template.

:::::::::::::::::::::::::::::: challenge

### Adapting the lesson to a local HPC environment

Apply the following customizations to your fork of `hpc-intro` to adapt the lesson to a different HPC environment.

1. Customize the shell prompt displayed in the lesson for the *local* and *remote* systems, by overriding the values of two more variables in `_config_options.yml`.
2. Override `modules/available-modules.Rmd` with representative output from `module avail` on your HPC system. Save the file content in `YourCustomizationDirectory/snippets/modules/available-modules.Rmd`. Identify the lesson section in which this snippet is used.

::::::::::::::::: solution

1. Add customized prompts to `YourCustomizationDirectory/_config_options.yml`:

    ```yaml
    local:
      prompt: "[dorothy@kansas:~]$"
    remote:
      prompt: "[dorothy@yellow-brick-road ~]$"
    ```

2. Create a new directory, `YourCustomizationDirectory/snippets/modules`, and add a new file to it, `available-modules.Rmd`:

    ````markdown
    ```bash
    `r config$remote$prompt` module avail | less
    ```

    ```output
    ~~~ /cvmfs/pilot.eessi-hpc.org/2020.12/software/x86_64/amd/zen2/modules/all ~~~
    MyCustomModule/3.16.4-GCCcore-x.y.z             Modulezz/v2026-custom

    [removed most of the output here for clarity]

    Where:
    L:        Module is loaded
    D:        Default Module
    Aliases exist: foo/1.2.3 (1.2) means that
                "module load foo/1.2" will load foo/1.2.3

    Use "module spider" to find all possible modules and extensions.
    Use "module keyword key1 key2 ..." to search for all possible modules matching
    any of the "keys".
    ```
    ````

    When built into your lesson, this snippet will be inserted into the *Listing Available Modules* subsection of the *Accessing software via Modules* episode of the lesson ([location in the central version of the lesson for reference](https://hpc-carpentry.github.io/hpc-intro/15-modules.html#listing-available-modules)).

::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::

::: caution

### Adding additional content

Sometimes you may need to add additional content to the lesson.
The current lesson curriculum has been tried and tested to fit into the 1-day (two half-days) schedule.
Adding significant content to the lesson material will likely skew the time needed to teach the lesson.
You should keep additional content to a minimum, expand the timeframe, and/or remove other content from the workshop.

:::::::::::

::::::::::::::::::::::::::::::::::::: keypoints 

- Customize the lesson only when doing so improves its relevance to the local HPC environment.
- Use configuration variables to override individual values in the lesson.
- Use snippets to replace selected content blocks with cluster-specific examples.
- Keep customizations minimal because deviations from the core curriculum introduce maintenance overhead.
- Avoid adding substantial course content without adjusting the workshop schedule.

::::::::::::::::::::::::::::::::::::::::::::::::
