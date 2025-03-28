# Notes

## Mount a NAS

Source: https://atlassc.net/2021/08/10/mount-synology-with-cifs-utils-on-ubuntu/

Get the IP address of your nas.

```bash
sudo apt-get install cifs-utils

sudo mkdir /mnt/<name-of-dir-to-mount-to>
```

Add this to bottom of `/etc/fstab`. Use `sudo` to edit
Edit `/etc/fstab`

```bash
sudo vim /etc/fstab/
```

```bash
# Add this to the bottom of /etc/fstab
//<ipofnas>/Bank0 /mnt/<name-of-dir-to-mount-to> cifs rw,dir_mode=0777,file_mode=0777,vers=2.0,username=<username>,password=<passwd> 0 0

# Reload /etc/fstab
systemctl daemon-reload

# Mount
sudo mount -a
```


```bash
> pytest-3.9 --help
Traceback (most recent call last):
  File "/usr/bin/pytest-3.9", line 5, in <module>
    from pytest import console_main
  File "/usr/lib/python3.9/site-packages/pytest/__init__.py", line 5, in <module>
    from _pytest._code import ExceptionInfo
  File "/usr/lib/python3.9/site-packages/_pytest/_code/__init__.py", line 2, in <module>
    from .code import Code
  File "/usr/lib/python3.9/site-packages/_pytest/_code/code.py", line 60, in <module>
    from exceptiongroup import BaseExceptionGroup
ModuleNotFoundError: No module named 'exceptiongroup'
```

Pytest was not installed properly.


[Cygwin `pytest` documentation](https://www.cygwin.com/packages/summary/python39-pytest.html)

Dependencies:
[python39](https://www.cygwin.com/packages/summary/python39.html), [python39-iniconfig](https://www.cygwin.com/packages/summary/python39-iniconfig.html), [python39-packaging](https://www.cygwin.com/packages/summary/python39-packaging.html), [python39-pluggy](https://www.cygwin.com/packages/summary/python39-pluggy.html), [python39-toml](https://www.cygwin.com/packages/summary/python39-toml.html)