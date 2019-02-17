Below is a table containing the Deployment Type Variables and their value types

| ParameterName       | Description                                                                                                              | Data Type | Values                                                   | Can Be Environment Scoped? |
|---------------------|--------------------------------------------------------------------------------------------------------------------------|-----------|----------------------------------------------------------|----------------------------|
| Label               | The Name that will be displayed to the user in ODMP                                                                      | string    | Any Name you want                                        | No                         |
| Order               | What order in the list it shows up in                                                                                    | int       | 0                                                        | No                         |
| Visible             | Is it visible to the user                                                                                                | bool      | false                                                    | No                         |
| GuidedFailureMode   | Does the Deployment Type use guided failure                                                                              | bool      | false                                                    | Yes                        |
| ReleaseType         | The release Type to return                                                                                               | string    | Current, LatestRelease, FullList, LatestMinor, Targeted* | Yes                        |
| PreviousDeployCheck | Check to see if it has a previous deployment** | bool      | false                                                    | Yes                        |

*This will only work with deployment types that are accessible via CLI

**This must be set to true for Current and LatestMinor

| ReleaseType   | Description                                                                         | PreviousDeployCheckRequired | Special Notes                                                                                                                            |
|---------------|-------------------------------------------------------------------------------------|-----------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| Current       | Deploys the release that is currently deployed to the environment                   | Yes                         |                                                                                                                                          |
| LatestRelease | Deploys the latest release version, found by using Octopus's SemanticVersion Object | No                          |                                                                                                                                          |
| FullList      | Provides a full list of Releases for the user to choose from.                       | No                          | When accising via CLI if no release is chosen it will default to the latest release, if you pass the -r flag you can specify the release |
| LatestMinor   | Deploys the latest Minor release of the Current Major release the project is on     | Yes                         |                                                                                                                                          |
| Targeted      | The User Enters in the release to deploy.                                           | No                          | This will not function in GUI mode.  Projects with this Deployment Type should not be made visible.                                      |