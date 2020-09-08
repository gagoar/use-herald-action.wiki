## Validate if the issue is present in the PR's description

Every PR's description requires an [issue](https://github.com/gagoar/use-herald-action/issues/new). The markdown is already provided when one creates the PR and is expected to be in the same line.

``` md

<!--- IMPORTANT: Please do not create a Pull Request without [creating an issue first](https://github.com/gagoar/use-herald-action/issues/new) -->

<!--- write down the issue related to this  PR-->

**Issue Reference**: #117 

....
```

You can also add a [modifier](https://docs.github.com/en/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword) like `fixes`: 

``` md

<!--- IMPORTANT: Please do not create a Pull Request without [creating an issue first](https://github.com/gagoar/use-herald-action/issues/new) -->

<!--- write down the issue related to this  PR-->

**Issue Reference**: fixes #117 

....
```

## Validate `Description` title is present

Every PR's description requires a Description. The markdown is already provided when the PR is created.

``` md

## Description

<!--- Describe your changes in detail -->
This is a useful Description of the changes 

....
```