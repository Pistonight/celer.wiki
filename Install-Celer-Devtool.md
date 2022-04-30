Celer Devtool is a native program that loads route files from you computer and sends them to the web app for preview

## Install/Update with Setup Script (Recommended)
#### Windows
1. Open Powershell as Administrator [click here if you don't know how](https://www.google.com/search?q=how+to+open+powershell+as+administrator&rlz=1C1VDKB_enUS959US959&oq=how+to+open+powershell+as+administrator&aqs=chrome..69i57.4261j0j7&sourceid=chrome&ie=UTF-8)
2. Copy and paste this command into powershell and run 
```powershell
iwr -useb https://celer.itntpiston.app/setup-windows.ps1 | iex
```
3. Choose 1 to install/update and 2 to uninstall
4. Type where you want to install, or leave empty to install to default location `~/.celer`. Press enter
5. The script will download the latest release and install it automatically. Restart powershell when it's done
6. run `celer` to verify installation 

**NOTE** If you see an error when you restart powershell about script execution is not allowed, execute the following command to change the execution policy
```powershell
Set-ExecutionPolicy RemoteSigned
```
Restart powershell and now it should work

#### Linux/Mac
If you are installing to a location that needs root permission:
```shell
sudo su -c "bash <(curl -s https://celer.itntpiston.app/setup.sh)" root
```
Otherwise:
```shell
bash <(curl -s https://celer.itntpiston.app/setup.sh)
```

## Uninstall with Setup Script
If you want to uninstall celer. Follow the same setups above to load the setup scripts, and choose `Uninstall` instead of `Install/Update`

## Manual Install
You can download the binary yourself from the release page if you would like.