## How to deploy to Azure

Currently (as for 24.10.2018) recommended deployment is done via Visual Studio publishing mechanism.
GitHub continous development integration is bugged and fails on automated deployment.

Suggested steps to be performed on Azure:
1. Add application setting: SCM_COMMAND_IDLE_TIMEOUT with value: 1200
2. Add application setting: WEBSITE_NODE_DEFAULT_VERSION with value: 8.11.1
3. Add your sql server connection string