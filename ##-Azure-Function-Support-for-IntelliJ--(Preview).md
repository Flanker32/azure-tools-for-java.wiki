## Azure Function Support for IntelliJ  (Preview)

> Notice: Function support is still in alpha stage, UI and functionality may be changed or removed in the stable release.


#### Alpha Bits:

You may get the alpha bits from :

- IntelliJ 2019.2 : 

- IntelliJ 2019.3 : 

#### Installation

1. Open IntelliJ

2. Open Settings Form by File -> Settings

3. Select Plugins in left panel

4. Click the tools button and select 'Install Plugin from Disk'

5. Select IntelliJ function support bits and click OK

### Features

#### Create Function Project

#### Create Function Triggers

#### Local Run and Debug

Plugin could help you compile the function project, generate function resources (function.json) and run your function in lcoal machine, notice, this feature requires function cli installed in your machine, you may get the latest build from here

Here are the guidence to run your function 

1. Right click your project in IntelliJ Project explorer, select Azure -> Run Functions

2. Select module, staging folder and function cli location
    -  Staging folder is the output directory of compiled function project
    - Function Cli refers to Azure function core tools location, plugin will help you set this value by default, however, if plugin didn't get the value correctly or you want to use your own cli verison, you may change the value manually
3. Set app settings
    - You could add or delete app settings by click "Add" or "Remove" Button in app settings table menu
    - You could import App Settings from local.settings.json(Should be in your project root folder) or existing Function App(Need sign in) by click "Import Button"
    - You could export app settings by click export button in app settings table menu as well.
4. Click Run, plugin will help you generate run configurations and run your function project with function cli

5. To debug project, select generated run configuration and click debug button 

> You may generate run configuration directly in "Run/Debug Configurations" and run/debug your function project, besides, you could also trigger run/debug by line mark


#### Deploy Function

Plugin could help you create function app in azure and deploy your function project(Requires Azure Sign in), here are the guidence to run your function 

1. Right click your project in IntelliJ Project explorer, select Azure -> Deploy Azure Functions

2. Select target function app
    - You could create a new function app in this stage
        1. Click "Create Function App..." in Function drop down
        2. Set your function name, select Subscription, target platform, resource group and app service plan
            - You could create resource group and app service plan in correspond dropdown
        3. Set App Settings, you may refer the same step in Local run
        4. Click OK, plugin will help you create resoure in Azure
3. Set Module, staging folders and App Setting, you may refer the steps in local run

4. Click OK and plugin will help you do the deploy job


#### Know issues
1. Deploy status will not print to IntelliJ Console