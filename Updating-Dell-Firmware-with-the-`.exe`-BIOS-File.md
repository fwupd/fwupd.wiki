> [!NOTICE]  
> This is not an official method to upgrade the BIOS, although it is supported. All procedures worked for the author, but **your mileage may vary**.

> [!NOTICE]  
> These procedures _may_ work for other vendors like Lenovo, but they have only been tested on a Dell laptop.

Dell provides `.exe` files for the latest BIOS versions on its website. Sometimes, these updates appear there earlier than on LVFS. Firmware updates using `.exe` files are not supported by the `fwupdmgr install` command, but there are two alternative methods:

- Using `fwupdtool` directly
- Using the Python script found under fwupd’s `contrib/firmware_packager` folder
    
> [!WARNING]  
> Neither `fwupdtool` nor the Python script checks whether you're attempting to re-flash the same BIOS version.  
> As a result, a firmware update will **ALWAYS** be scheduled for the next reboot, regardless of whether it's a newer version or the one already installed. A workaround is provided below.

## Using `fwupdtool`

Run:
```sh
fwupdtool install-blob <.exe file path> <device ID>
```
You can find the device ID by running `fwupdtool get-devices`. It may also work without specifying the ID.

## Using the Python Script

The script is located at  
[contrib/firmware_packager/install_dell_bios_exe.py](https://github.com/fwupd/fwupd/blob/main/contrib/firmware_packager/install_dell_bios_exe.py)

Usage:
```sh
python3 install_dell_bios_exe.py <.exe file path> <device ID>
```

The device ID is optional here as well.

Another script in the same `contrib/` folder, [firmware_packager.py](https://github.com/fwupd/fwupd/blob/main/contrib/firmware_packager/firmware_packager.py),  
can extract a `.cab` file from the `.exe`. You can then install it using `fwupdmgr install`, which allows detection of whether the version is newer than the one already installed.
