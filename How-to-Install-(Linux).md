This installation guide is only for Linux-based machine. We don't support Mac and Windows for now.

Here's how to install M2TP Library:

1. Go to [the latest release](https://github.com/Thor-x86/m2tp/releases) and download **linux-m2tp.zip** file
2. Extract the downloaded **linux-m2tp.zip** file
3. Copy all **.so** files into `/usr/local/lib` directory, you might need to use terminal and sudo for that

**Done!**

# Linker Problem Fix

On some distro, you can't find manually-installed library while compiling your program. First, Open your terminal and enter:

```bash
echo $LD_LIBRARY_PATH
```

If you see `/usr/local/bin`, then you just have to restart. Otherwise, follow this steps:

1. Use terminal, enter:
   ```bash
   nano ~/.bashrc
   ```
2. Add this line:
   ```bash
   export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib
   ```
3. Hit **CTRL+C** then hit **y** then enter
4. Reboot your computer