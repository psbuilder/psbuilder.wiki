# Regular computers (Windows, personal GNU/Linux, Mac, etc.)
Go to our [releases page](https://github.com/psbuilder/psbuilder/releases) to get the app.
# GitHub Actions (but not Azure DevOps)
Add the following step before the first step that invokes the `PsBuilder.init` script:
```yaml
- name: Checkout PsBuilder repo
  uses: actions/checkout@v2
  with:
    repository: psbuilder/psbuilder
```
This installs the latest PsBuilder as a git repository. To execute the builder:
```yaml
- name: Invoke PsBuilder
  run: D:\a\psbuilder\psbuilder\PsBuilder.init.ps1
```
