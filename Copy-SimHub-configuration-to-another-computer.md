# Migrating SimHub to a New Computer

## Steps

1. **Backup your SimHub folder from the old computer**
   ```text
   C:\Program Files (x86)\SimHub\
   ```
   Copy the entire folder and paste it in the **same location** on the new computer.

2. **Reset installed packages**
   On the new computer, delete:
   ```text
   C:\Program Files (x86)\SimHub\Packages\PackagesInstalled.json
   ```
   This will force all drivers and dependencies to be reinstalled.

3. **Install the latest SimHub version**
   Install it to:
   ```text
   C:\Program Files (x86)\SimHub\
   ```
   All your settings, dashboards, and profiles will be recovered automatically.

4. **Reapplying your license**  

    If you had a licence, use the original license file sent to you by email.  
    *For safety reasons, copies of license files are **not** provided once activated.*



## Limitations & Tips

- **Controller names may change**  
  New hardware will be detected as new devices.  
  To reduce the impact, delete:
  ```text
  C:\Program Files (x86)\SimHub\PluginsData\Common\JoystickNames.json
  ```

- **ShakeIt sound card settings won’t transfer**  
  Effects profiles are preserved, but sound card mappings are not.  
  Export them from the old computer and reimport them on the new one.


