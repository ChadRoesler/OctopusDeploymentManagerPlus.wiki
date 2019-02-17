In your Deployment Process Type Deployment group:
Create a Project in that Group with a name of your choosing, usually referring to that these are required steps that all deployment processes will complete.

1. Add empty steps to the Deployment process that are Named after the steps that are required.
*I tend to use "Run a Script" Steps that are poweshell, run on the Octopus Server with the Script of:
`Write-Host "StepNameHere"`

2. In the Project Variables Add the Following Variables with the values:

| ParameterName       | Value       | EnvironmentScope |
|---------------------|-------------|------------------|
| Label               | ProjectName | (N\A)            |
| Order               | 0           | (N\A)            |
| Visible             | false       | (N\A)            |
| GuidedFailureMode   | false       | (N\A)            |
| ReleaseType         | Current*    | (N\A)            |
| PreviousDeployCheck | false       | (N\A)            |

*Really any  works here

3. Create a Release with the version of your choosing.

4. Add this to the Config file AppSetting: RequiredStepsProject