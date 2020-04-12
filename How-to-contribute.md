# Configure Workspace
If your intention is to contibute to FIMET project follow the nexts steps

## Download Eclipse RCP and plugins

Download **Eclipse IDE for RCP and RAP Developers** [**here**](https://www.eclipse.org/downloads/packages/release/2018-12/r/eclipse-ide-rcp-and-rap-developers) for Windows 64 bit

Download the FIMET code or clone the project with Git

![FIMETWorkpace](https://user-images.githubusercontent.com/6531429/79062311-bb568100-7c5e-11ea-9685-9875f98265fd.png)

Open Eclipse RCP and import the plugin-projects

![ImportPlugins1](https://user-images.githubusercontent.com/6531429/79062159-459de580-7c5d-11ea-9f49-fcd9cd05d96c.PNG)
![ImportPlugins2](https://user-images.githubusercontent.com/6531429/79062160-4767a900-7c5d-11ea-8805-240db7f710d4.PNG)


## Run the application
Right click on com.fimet.editor.usecase project **Debug As > Eclipse Application** (maybe you must clean the projects **Project > Clean..**)

This process can take a few minutes the first time because a internal data base is created! (EclipseRCP\plugins\com.fimet\persistence\fimet.db)

![DebugEclipseApplication](https://user-images.githubusercontent.com/6531429/79062167-52bad480-7c5d-11ea-8b8e-7ff5a7c1a3f4.png)

You can see [this page](https://github.com/kirose/fimet/wiki/Hello-World) for a Hello World example!

If you intention is not be a rcp programmer I recomend [see](https://github.com/kirose/fimet/wiki/Classes-Structure) for the classes structure

If you are new in Eclipse RCP 3 I recomend [visit](https://o7planning.org/en/10185/eclipse-rcp-3-tutorial-for-beginners-workbench-application)
