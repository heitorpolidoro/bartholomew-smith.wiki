Manage the Bartholomew Smith features related to Releases, which are:
- [Release on commit command](#release-on-commit-command)
---
### Release on Commit Command
Create releases using commands in commits message with automatic release notes. The commands are:
- `[release:1.2.3]`: Will create a release `1.2.3`
- `[release:major]`: Will create a release based on the latest release increasing the _major_ value. 
If the latest release are `1.2.3` will create the release `2.0.0`
- `[release:minor]`: Will create a release based on the latest release  increasing the _minor_ value.
If the latest release are `1.2.3` will create the release `1.3.0`
- `[release:bugfix]` or `[release:patch]`: Will create a release based on the latest release 
increasing the _bugfix_ or _path_ value. 
If the latest release are `1.2.3` will create the release `1.2.4`

NOTE: The command of the latest commit will be used
![release](release.png)
---
You can disable all the features of Release Manager in `.bartholomew-smith.yml` file
```yaml
release_manager: 
  enable: false 
```
---
### Configuration
| Configuration       | values                                |
|---------------------|---------------------------------------|
| enabled             | `true` (default), `false`             |
Configuration exemple:

```yaml
release_manager:
  enabled: true
```
---
## Next features
- Command to cancel a release `[release:dont/no/cancel]` 
- Autorelease
  - configuration for:
    - relative version to automatically release
- Get latest release from file and update it
