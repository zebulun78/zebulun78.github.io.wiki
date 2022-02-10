![image](https://user-images.githubusercontent.com/18225219/153313985-c81e5be6-3306-410f-9299-bc780cff371b.png)


# Overview

There are various methods to employ application deployments using the Application Model in SCCM.  The following method can be used to account for most scenarios which will include MSI and/or EXE applications.

# Methodology
Software publishers will often distribute their applications via MSI or EXE installers with parameters and configuration options suited for Enterprise deployments, with a parameter which allows for silent installation.  In order to account for both of these installation types (including the various implementation styles for each), a script wrapper is often the best method for accounting for such diversity.  Utilizing a script wrapper framework usually saves time in the reproduction of apps in environments where application packaging is an on-going production.

The script wrapper method of Application Management in SCCM is designed to accommodate most scenarios.  In many cases, a copy of the old package along with an editing of the source location and version numbers is all that is needed to get a new package spun up.

# The Wrappers
There are various frameworks in the community which are offered as one-stop solutions.  They range from basic homebrew scripts that amount to a few lines of code, to full-fledged frameworks which include executables.  I will be focusing on two options, one for each side of this spectrum.  The first is a full-fledged framework called Powershell AppDeploy Toolkit (PSADT as it is widely known) which can assist in a wide range of app deployment methods, but is especially useful for workstation deployments where user interaction is desired. The second is a basic implementation which will accommodate most fully silent scenarios.

### Powershell AppDeploy Toolkit (PSADT)
![image](https://user-images.githubusercontent.com/18225219/153314193-92155935-ebb0-4d3a-81bc-4c4421dfa88c.png)
https://psappdeploytoolkit.com

This framework is robust and open-source, with a large community of support.  This framework offers expanded log capturing, a popup notification framework, and detection logic scripts.  The whole gamut of customization exists here.  While this solution is absolutely fully-featured, it can also be overkill.

For detailed information on how to implement this solution, see the docs on their website (above).

### Custom Wrapper

Sometimes keeping it simple is better.  A method I have used for quite a while is to use a Powershell script as a wrapper for the install and uninstall commands, with the detection logic being based on file version or registry entry information.  



The following is an example of a custom installation script, with a command line example for invoking either an executable or an MSI installer:

> Install.ps1
``` PowerShell
# Install Script

# Executables
Start-Process -FilePath "C:\Path\To\Installer.exe" -Wait -ArgumentList "/Param1 /Param2 /Etc" 

# MSI
Start-Process MSIEXEC.EXE -Wait -ArgumentList "/i C:\Path\To\Installer.msi /qn /norestart"
```

The following is an example of a custom uninstallation script, with a command line example for invoking either an executable or an MSI installer:
> Uninstall.ps1
``` PowerShell
# Uninstall Script

# Executables
Start-Process -FilePath "C:\Path\To\Program\Uninstaller.exe" -Wait -ArgumentList "/Param1 /Param2 /Etc" 

# MSI
Start-Process MSIEXEC.EXE -Wait -ArgumentList "/x C:\Path\To\Program\Uninstaller.msi /qn /norestart"
```


# Management Techniques
The following categories will outline the configuration for applications at each level during creation, deployment, and upgrade (migration).

### Application Creation
The initial creation of the application will follow this basic outline:

1. Create a new application
2. Manually specify the application information
3. Enter general application information including:
:star: Name - Include only the software name, no version or publisher information here
:star: Publisher - Include the primary publisher only, no software categories
:star: Software Version - Try to be as specific as possible, with revision number
:star: Date Published - Today's date
4. Enter Software Center app information
:star: Localized application name - This is the name that shows up for the app in the Software Center.
:star: Icon - Try to include icons for apps that will be available to users for deployment.  This makes browsing through the Software Center much easier.
5. Create a [Deployment Type](#deployment-types) 
6. Distribute Content
7. Deploy the Application



https://docs.microsoft.com/en-us/mem/configmgr/apps/deploy-use/create-applications

Create Application Wizard
![image](https://user-images.githubusercontent.com/18225219/153306996-67070bc9-bfca-4764-90ad-9d98b7a7eaa2.png)

General Information
![image](https://user-images.githubusercontent.com/18225219/153308577-d5fecbba-cce5-4239-8f83-d5c3587b0015.png)

Software Center
![image](https://user-images.githubusercontent.com/18225219/153308646-f41603ab-8b7f-4bc2-beab-14cead6e9068.png)




### Deployment Types
https://docs.microsoft.com/en-us/mem/configmgr/apps/deploy-use/create-applications#bkmk_create-dt

General
![image](https://user-images.githubusercontent.com/18225219/153308787-272c8bcb-fad1-4802-ac3c-e192dc129918.png)

Content
![image](https://user-images.githubusercontent.com/18225219/153311939-9c163ce4-bd1a-4a73-ab03-82fa32128540.png)


User Experience
![image](https://user-images.githubusercontent.com/18225219/153311570-b0d2f10e-0867-4856-a033-950e3d3cadf6.png)
![image](https://user-images.githubusercontent.com/18225219/153311948-5df9d060-30da-4509-8a1c-9e5de426d711.png)



### Detection Methods
https://docs.microsoft.com/en-us/mem/configmgr/apps/deploy-use/create-applications#bkmk_dt-detect

FileSystem File Version
![image](https://user-images.githubusercontent.com/18225219/153311488-0b02a72f-adfe-4525-83e3-aa0e80255c42.png)




### Application Deployment
https://docs.microsoft.com/en-us/mem/configmgr/apps/deploy-use/deploy-applications
https://docs.microsoft.com/en-us/mem/configmgr/apps/deploy-use/install-app-for-device

### Managing Application Upgrades
In most environments that have been around for longer than a few months, the need to manage application versions and upgrade methodology becomes apparent.  Most software publishers follow a consistent pattern of installer patterns, allowing for some degree of duplication from one application package to the next.  My preferred model of application upgrades is to copy an existing version of application package, and editing the following for the new version:

1. Update 



### Uninstalling Applications





