Your deployments types and required steps projects should all have a release of the version specified in the config file.
when changes are made to the deployment types process, you may either delete the release of the version you have specified and recreate it or create a new release and update all other deployment type releases to be the same version.

1. Create a release across all deployments type of the same version.
2. Add this version to the Config file AppSetting: DeploymentTypeReleaseVersion