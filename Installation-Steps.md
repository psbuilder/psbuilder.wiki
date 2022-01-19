# Regular computers (Windows, personal GNU/Linux, Mac, etc.)
Go to our [releases page](https://github.com/psbuilder/psbuilder/releases) to download the app.

If you do not want to use releases to download PsBuilder, your only option is Git. Use the following command:
```
git clone https://github.com/psbuilder/psbuilder.git psbuilder
```
# GitHub Actions (but not Azure DevOps)
Add the following step before the first step that invokes the `PsBuilder.init` script:
```yaml
- name: Checkout PsBuilder repo
  uses: actions/checkout@v2
  with:
    repository: psbuilder/psbuilder
```
This installs the latest PsBuilder as a git repository. To execute the builder (Windows runners only):
```yaml
- name: Invoke PsBuilder
  run: D:\a\psbuilder\psbuilder\PsBuilder.init.ps1
```