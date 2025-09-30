# PuTTY Configuration

This page describes how to access a configuration file for a saved PuTTY session. Each saved session is saved in a `*.reg` file and can be imported or exported through the Windows `Registry Editor`.

## Access Saved Session Configurations

1. `Windows key` + `r`, type `regedit`. Click `OK`.

   <img width="399" height="206" alt="image" src="https://github.com/user-attachments/assets/bfccf5ec-e6f5-44b4-9730-d0dffa991187" />


1. On the left sidebar, navigate to `HKEY_CURRENT_USER/SOFTWARE/SimonTatham/PuTTY/Sessions/<saved-session-name>`. By default, there should be a saved session called `Default%20Settings`. 

   **Note:** `%20` corresponds with the ASCII code for space, so `Default%20Settings` translates to `Default Settings`

   <img width="910" height="762" alt="image" src="https://github.com/user-attachments/assets/550ee793-8b48-4f93-a801-4cfb8dc54785" />

## Export Configuration

1. From the Registry Editor, [access the saved configuration](#Access-Saved-Session-Configurations) you would like to export.

1. Right-click on the directory corresponding with the saved session to export. Select `Export`.

   <img width="910" height="348" alt="image" src="https://github.com/user-attachments/assets/e0d10566-3d1a-4bef-a454-3c1f47370625" />

1. Name the file and save the configuration in your preferred location.

   <img width="557" height="514" alt="image" src="https://github.com/user-attachments/assets/d2818f07-c632-4de5-a318-130ffbd222be" />

## Import Configuration

1. From the Registry Editor, go to `File > Import`.

   <img width="910" height="348" alt="image" src="https://github.com/user-attachments/assets/a0799d32-404e-46df-a525-cb0ed6c84aa3" />

1. Navigate to the saved configuration `.reg` file. Click `Open`.

   <img width="669" height="299" alt="image" src="https://github.com/user-attachments/assets/c5999263-f30e-4a9f-8662-14c7fae15575" />

1. There will be a dialog box confirming that settings were imported. Click `OK`.

   <img width="558" height="148" alt="image" src="https://github.com/user-attachments/assets/19868cf9-b806-4358-a622-69b4b5726158" />
