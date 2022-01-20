# Regular computers (Windows, desktop GNU/Linux, Mac, etc.)
Go to our [releases page](https://github.com/psbuilder/psbuilder/releases) to download the app. You can get the latest version [here](https://github.com/psbuilder/psbuilder/releases/latest).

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
- run: D:\a\psbuilder\psbuilder\PsBuilder.init.ps1
```
## Stable
This only works on Linux since it uses a container action. For other runners, use `Invoke-WebRequest` on `pwsh` instead.
```yaml
- uses: dsaltares/fetch-gh-release-asset@master
  with:
   repo: "psbuilder/psbuilder"
   version: "tags/v1.0"
   file: "PsBuilder.ps1"
   token: ${{ secrets.GITHUB_TOKEN }} # This is the generic token, but some workflows require a PAT
```