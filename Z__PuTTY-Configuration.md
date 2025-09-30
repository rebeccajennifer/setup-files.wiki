# PuTTY Configuration

This page describes how to access a configuration file for a saved PuTTY session. Each saved session is saved in a `*.reg` file and can be imported or exported through the Windows `Registry Editor`.

---
## Access Saved Session Configurations

1. `Windows key` + `r`, type `regedit`. Click `OK`.

   <img width="399" height="206" alt="image" src="https://github.com/user-attachments/assets/bfccf5ec-e6f5-44b4-9730-d0dffa991187" />


1. On the left sidebar, navigate to `HKEY_CURRENT_USER/SOFTWARE/SimonTatham/PuTTY/Sessions/<saved-session-name>`. By default, there should be a saved session called `Default%20Settings`. 

   **Note:** `%20` corresponds with the ASCII code for space, so `Default%20Settings` translates to `Default Settings`

   <img width="910" height="762" alt="image" src="https://github.com/user-attachments/assets/550ee793-8b48-4f93-a801-4cfb8dc54785" />

---
## Export Configuration

1. From the Registry Editor, [access the saved configuration](#Access-Saved-Session-Configurations) you would like to export.

1. Right-click on the directory corresponding with the saved session to export. Select `Export`.

   <img width="910" height="348" alt="image" src="https://github.com/user-attachments/assets/e0d10566-3d1a-4bef-a454-3c1f47370625" />

1. Name the file and save the configuration in your preferred location.

   <img width="557" height="514" alt="image" src="https://github.com/user-attachments/assets/d2818f07-c632-4de5-a318-130ffbd222be" />

---
## Import Configuration

1. From the Registry Editor, go to `File > Import`.

   <img width="910" height="348" alt="image" src="https://github.com/user-attachments/assets/a0799d32-404e-46df-a525-cb0ed6c84aa3" />

1. Navigate to the saved configuration `.reg` file. Click `Open`.

   <img width="669" height="299" alt="image" src="https://github.com/user-attachments/assets/c5999263-f30e-4a9f-8662-14c7fae15575" />

1. There will be a dialog box confirming that settings were imported. Click `OK`.

   <img width="558" height="148" alt="image" src="https://github.com/user-attachments/assets/19868cf9-b806-4358-a622-69b4b5726158" />

---

## Color Theme

In the `.reg` file of a saved session configuration, the colors can be found in the section of text where lines are in the following format:

`"Colour#"="#,#,#"`.

### Color Labels

Note that `#` of `Colour#` does *not* correspond with normal ANSI colors, i.e. 0 = black, 1 = red, etc. The meaning of the color labels are listed in the table below.

Label | Color
-|-
`Colour0`  | Foreground
`Colour1`  | Bright Foreground
`Colour2`  | Background
`Colour3`  | Bright Background
`Colour4`  | Cursor Foreground
`Colour5`  | Cursor Background
`Colour6`  | Black
`Colour7`  | Bright Black
`Colour8`  | Red
`Colour9`  | Bright Red
`Colour10` | Green
`Colour11` | Bright Green
`Colour12` | Yellow
`Colour13` | Bright Yellow
`Colour14` | Blue
`Colour15` | Bright Blue
`Colour16` | Magenta
`Colour17` | Bright Magenta
`Colour18` | Cyan
`Colour19` | Bright Cyan
`Colour20` | White 
`Colour21` | Bright White

### Sample Color Theme Section
```
"Colour0" ="187, 187, 187"
"Colour1" ="255, 255, 255"
"Colour2" =" 28,  28,  28"
"Colour3" =" 95,  95,  95"
"Colour4" =" 12,  12,  12"
"Colour5" ="255, 135,  95"
"Colour6" =" 18,  18,  18"
"Colour7" =" 48,  48,  48"
"Colour8" ="215,  95, 135"
"Colour9" ="255,  95, 135"
"Colour10"="135, 215,  95"
"Colour11"="135, 255,  95"
"Colour12"="255, 135,  95"
"Colour13"="215, 215,  95"
"Colour14"=" 95, 135, 215"
"Colour15"=" 95, 135, 255"
"Colour16"="175,  95, 215"
"Colour17"="175,  95, 255"
"Colour18"=" 95, 175, 215"
"Colour19"=" 95, 175, 255"
"Colour20"="215, 215, 215"
"Colour21"="255, 255, 255"
```

---

### All PuTTY Configurations

#### Session

<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/b5320b88-7286-426e-854a-0ef39c161685" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/cbbd6240-3612-43cb-bc6d-efb35c2bf1c8" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/3db4e15a-9958-4b82-a834-a60f2d23190a" />

#### Terminal
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/73bbd3c3-c75d-4e2e-8fe9-4f9e0108f84b" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/26a5775a-7fed-480b-bdb4-a381745d4094" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/4867ccb0-9331-408c-b4dc-eb4c46d083a1" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/388ce05c-3c64-480e-b9e4-3ffc8dd00726" />

#### Window
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/b9ba96f3-f4b1-450c-81d8-cfb213889e33" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/4ca25aa8-2a01-43cf-af5a-aa5acd67cab6" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/2a33e769-f9be-43c8-8ee2-1571ceb1752b" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/06506234-0568-4a09-a2ce-0585df4d0cff" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/7dc02dc4-795e-462a-96b2-0bf491c74772" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/e50f175e-cb2f-48c0-9e70-9b9f4e23bace" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/df698673-49a4-4798-b347-407565aefbef" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/534e3219-943c-4a61-b63e-0007279b99c8" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/df6eea31-e2e6-4a46-9222-1c6df015eb27" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/a06047fc-441c-434b-9a7e-b3500d0b8387" />

#### Connection

<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/9acbadec-3bae-483c-9806-ff899fc9d24f" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/8694d3a6-c9a4-40b8-b625-ff2d25c1645b" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/b645b0e8-408c-4ae4-92f1-868f2aaac67a" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/983856fb-0d8d-4941-aa2c-637af5346dba" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/4294845b-d7b2-4490-9967-7fc2d4b8fe8e" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/c39fdc21-34fe-43e7-ae8d-e0eba3259904" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/6449c8bc-94cf-41ac-8a71-125b4e8c2fd2" />

##### Auth

<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/3131ce3c-b75c-4c74-85d4-707291aa1663" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/a71149e6-43f6-40a5-97ee-bd09ebcce502" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/e9ff4cf2-ab20-48e9-8bb1-37f2f78937c8" />


<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/ec5785ed-fd48-4cd3-8d06-b00083724880" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/5ed39a89-b82f-42ba-bf52-00a6de15e44f" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/d1cc17f8-cf4c-4099-be03-4c002a37132e" />

##### Bugs
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/7799732a-ca7b-4de1-b9af-3b148b47c405" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/c0334908-ce14-40a6-b86d-62bb7f0a2629" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/b428f007-3685-4a18-b5c6-5adb784e83bb" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/b283b949-da7d-4880-a3f7-10059d24fa6d" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/54b8630f-c595-4d89-b193-aef2ab9df99f" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/03c2f6aa-5659-4d1e-85a7-1ed930049647" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/d4fa7e62-753c-4db2-bc19-1f52b4439092" />

