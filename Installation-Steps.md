# Regular computers (Windows, personal GNU/Linux, Mac, etc.)
Go to our [releases page](https://github.com/psbuilder/psbuilder/releases) to download the installer.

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
This installs the latest PsBuilder as a git repository. **Note that you may get broken curves around the edge, so it is recommended to run a command to install a stable PsBuilder version instead by running the example below.** To execute the builder (Windows runners only):
```yaml
- name: Invoke PsBuilder
  run: D:\a\psbuilder\psbuilder\PsBuilder.init.ps1
```
## Use installer for stable PsBuilder (Windows runners only, again!)
```yaml
- name: Install stable PsBuilder
  run: D:\a\psbuilder\psbuilder\installer.ps1
```
