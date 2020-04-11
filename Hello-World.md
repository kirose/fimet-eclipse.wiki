# Configure Eclipse with FIMET
Download **Eclipse 2018-12** [**here**](https://www.eclipse.org/downloads/packages/release/2018-12/r) for Windows 64 bit

Download **FIMET-eclipse-plugins-2018-12.rar**

![DownloadEcilpse](https://user-images.githubusercontent.com/6531429/79032776-b7e3cc80-7b6e-11ea-869d-86f7d080229f.png)

Unzip **Eclipse 2018-12** and unrar the jars from **FIMET-eclipse-plugins-2018-12.rar** inside **eclipse\plugins**

![AddPluginsEclipse](https://user-images.githubusercontent.com/6531429/79032850-3b052280-7b6f-11ea-96dc-fde671268baf.png)

Execute ecilpse\eclipse.exe

## Open FIMET Perspective

![OpenFimetPerspective](https://user-images.githubusercontent.com/6531429/79032367-70a80c80-7b6b-11ea-93e4-94c99a060f51.png)

## Create New FIMET Project with use cases

Select **New > FIMET Project** for open **New FIMET project wizard**

![NewFimetProject](https://user-images.githubusercontent.com/6531429/79032530-e9f42f00-7b6c-11ea-9244-733d0701daf9.png)

Set the project name and click on **Next**

![WizardNewFimetProjectPage1](https://user-images.githubusercontent.com/6531429/79032499-aef1fb80-7b6c-11ea-97d0-60be14a0acc2.png)

Click on **New** for create a new use case then fill the form and click on **Serach** for use a message template

![WizardNewFimetProjectPage2](https://user-images.githubusercontent.com/6531429/79032500-af8a9200-7b6c-11ea-8e46-55949090d924.png)

![SearchCatalog](https://user-images.githubusercontent.com/6531429/79032972-0e053f80-7b70-11ea-969d-62b96148a525.PNG)

Click on **Finish**

![UseCaseHelloWorld](https://user-images.githubusercontent.com/6531429/79033191-b49e1000-7b71-11ea-9040-88a8f18c2cff.PNG)

## Run Use Case

Select the use case **right click > Use Case Options > Run Use Case** or double click on use case for open in **Use Case Editor** then click on Run Use Case

![RunUseCaseHelloWorld](https://user-images.githubusercontent.com/6531429/79033313-db107b00-7b72-11ea-87d5-e1a6dd914421.png)

![RunCompleteUseCaseHelloWorld](https://user-images.githubusercontent.com/6531429/79033362-43f7f300-7b73-11ea-960e-a4d82796408e.png)

For create new Socket connection go to [Sockets](https://github.com/kirose/fimet/wiki/Sockets),

Issuer is not required if you pretend send a ISO8583 message to other application without a issuer simulator you must uncheck the checkbox **Connect Issuer** on Use Case Editor