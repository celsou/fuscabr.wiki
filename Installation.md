## Summary

- [Automatic installation](#automatic-installation)
    - [Windows installer](#windows-installer)
    - [Linux installer](#linux-installer)
- [Manual installation](#manual-installation)
- [Uninstalling FUScaBR](#uninstalling-fuscabr)

## Automatic installation

### Windows installer

1. Download the file `FUScaBR_Setup_Windows.exe` and execute it

2. Select the language

![image](win1.png)

3. Click Next

![image](win2.png)

4. Accept license

![image](win3.png)

5. Select folder

![image](win4.png)

6. Click Next

![image](win5.png)

7. Click install

![image](win6.png)

8. Finish!

![image](win7.png)


### Linux installer

## Manual installation

To perform a manual installation of FUScaBR, follow these steps: 

- Download the [latest FUScaBR release](https://github.com/celsou/fuscabr/releases/latest/) (file `FUScaBR.zip`).
- Extract the file `FUScaBR.zip`
- Copy the `fuscabr` folder into the `resources/` folder in your ScadaBR installation
- In your ScadaBR installation, edit the `WEB-INF/tags/page.tag` and `WEB-INF/jsp/publicView.jsp` files. Add to these files a script tag with the content: `<script src="resources/fuscabr/fuscabr.js" defer></script>` 
- Clear your browser cache 

## Uninstalling FUScaBR
