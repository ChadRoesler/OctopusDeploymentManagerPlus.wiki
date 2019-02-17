In your Deployment Process Type Deployment group:
Create a Project in that Group with a name of your choosing, usually referring to what the steps in the deployment processes will complete.

1. Add empty steps to the Deployment process that are Named after the steps that are needed.
*I tend to use "Run a Script" Steps that are poweshell, run on the Octopus Server with the Script of:
`Write-Host "StepNameHere"`

2. In the Project Variables Add the Following Variables with the values:
[Variables Info](https://github.com/ChadRoesler/OctopusDeploymentManagerPlus/wiki/Deployment-Type-Project-Variables)

3. Create a Release with the version of your choosing.