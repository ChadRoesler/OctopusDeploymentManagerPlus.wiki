Accessing Octopus Deployment Manager Plus via CLI yields two options
* Deploy
* EncryptKey

## Deploy 
Deploy will prompt for the following input:
-p, --projectName: the Project Name to deploy to
-d, --deploymentType: the Project Name of the deployment type to deploy (not the name specified in the label variable)
-e, --environmentType: the environment to deploy to
-r, --release (optional): the release to deploy (used for deploymenttypes that have Targeted and FullList as their specified releasetype)
-a, --apiKey: An api key specified
-q, --queueDateTime (optional): the date and time of the deployment for queued deployments (if none is chosen the deployment will start immediately)

Once the parameters have been fulfilled the deployment will begin, it will not monitor the deployment process as it does with the GUI.  It will return the deployment link though.

## Encrypt
Encrypt will prompt for the following input:
-a, --adminApiKey: the admin api key that has unlimited access
-k, --keyOutputDirectory: the directory to output the key file too

Once the parameters have been fulfilled the encrypted api key will be displayed in the cmd and the file will be output to the directory listed.
