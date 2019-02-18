In OctopusDeploymentManagerPlus a system is used to help protect the admin Api Key.
A Encrypted Api Key and a Key File specific to that Encrypted key will be generated.

Open a Command Prompt and cd to the directory the Application is in.

Execute the following

`OctopusDeploymentManagerPlus Encrypt -a "#{YourApiKeyHere}" -k "#{DirectoryToOuputKeyFileTo}"`

The Key will be output as OctopusDeploymentManagerKey.dll to the directory listed above.
The Command Prompt will return the encrypted key.

Add this encrypted key to the Config file AppSetting: AdminApiKey
The key file will now need to be present in any OctopusDeploymentManagerPlus application that uses that encrypted admin api key.

These can be generated on a per user basis if you so choose, 