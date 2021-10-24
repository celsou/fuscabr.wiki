- [Automatic installation](#automatic-installation)
    - [Windows installer](#windows-installer)
    - [Linux installer](#linux-installer)
- [Manual installation](#manual-installation)
- [Uninstalling FUScaBR](#uninstalling-fuscabr)

## Automatic installation

### Windows installer

### Linux installer

## Manual installation

To perform a manual installation of FUScaBR, follow these steps: 

- Download the [latest FUScaBR release](https://github.com/celsou/fuscabr/releases/latest/) (file `FUScaBR.zip`).
- Extract the file `FUScaBR.zip`
- Copy the `fuscabr` folder into the `resources/` folder in your ScadaBR installation
- In your ScadaBR installation, edit the `WEB-INF/tags/page.tag` and `WEB-INF/jsp/publicView.jsp` files. Add to these files a script tag with the content: `<script src="resources/fuscabr/fuscabr.js" defer></script>` 
- Clear your browser cache 

## Uninstalling FUScaBR
