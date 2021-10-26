## Summary

- [Automatic installation](#automatic-installation)
    - [Windows installer](#windows-installer)
    - [Linux installer](#linux-installer)
- [Manual installation](#manual-installation)
- [Uninstalling FUScaBR](#uninstalling-fuscabr)

## Automatic installation

Since FUScaBR 2.1, there are installers that can automatically install and update FUScaBR on Windows and Linux. See how to use them in this section.

### Windows installer

To install or update FUScaBR on Windows, follow these steps:

1. Go to the [downloads page](https://github.com/celsou/fuscabr/releases/latest) and get the latest version of FUScaBR. Download the `FUScaBR_Setup_Windows.exe` file and execute it.

2. The FUScaBR installer for Windows will ask which language to use for the installation. Please choose the language properly, as FUScaBR will be installed in the language selected in this step. Click `OK` to proceed.

![image](win1.png)

3. An installer welcome screen will be displayed. Click `Next` to proceed.

![image](win2.png)

4. The FUScaBR license (MIT license) will be displayed. You must agree to the license to perform the installation. Click `Next` to proceed.

![image](win3.png)

5. In this step, you must inform **the folder where ScadaBR is installed**. If the path is incorrect, use the `Browse...` button to search for the correct path. Click `Next` to proceed.

![image](win4.png)

6. Under certain circumstances, a screen may be displayed notifying you that a version of FUScaBR is already installed. In this case, by clicking `Next`, the installer will remove the old version and update it with the new version.

**Important note:** if the same version or a newer version of FUScaBR is installed, the installer will display a warning and will not be able to continue the installation. In this case, you can choose to [install manually](#manual-installation).

![image](win5.png)

7. Once everything is ready for installation, a confirmation screen will appear. Click on `Install` to start the installation of FUScaBR and wait for the process to finish.

![image](win6.png)

8. After finishing the installation, click `Finish` on the installer screen to close the installer.

![image](win7.png)

9. Clear your browser's cache and enjoy FUScaBR!

### Linux installer

![image](lin1.png)

![image](lin2.png)

## Manual installation

To perform a manual installation of FUScaBR, follow these steps: 

- Go to the [downloads page](https://github.com/celsou/fuscabr/releases/latest) and get the latest version of FUScaBR. Download the `FUScaBR.zip` file.
- Extract the file `FUScaBR.zip`.
- Copy the `fuscabr` folder into the `resources/` folder in your ScadaBR installation.
- In your ScadaBR installation, edit the `WEB-INF/tags/page.tag` and `WEB-INF/jsp/publicView.jsp` files. Add to these files a script tag with the content: `<script src="resources/fuscabr/fuscabr.js" defer></script>`.
- Clear your browser's cache and enjoy FUScaBR!

## Uninstalling FUScaBR
