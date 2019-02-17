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