### 1) Downloads: All for Windowsx64
[cygwin download](https://cygwin.com/setup-x86_64.exe)

[cygwin customization best option](https://docs.google.com/uc?export=download&confirm=R9EE&id=0B5_wYgbEk-GZNmxfRmdmeWxUelE) / [cygwin customization if previous broken](https://docs.google.com/uc?id=0B5_wYgbEk-GZNmxfRmdmeWxUelE&export=download) / [cygwin customization last resort](https://drive.google.com/file/d/0B5_wYgbEk-GZNmxfRmdmeWxUelE/view?usp=sharing)

[git install link](https://github.com/git-for-windows/git/releases/download/v2.11.0.windows.1/Git-2.11.0-64-bit.exe)

[7z download](http://www.7-zip.org/a/7z1604-x64.exe)

[jars download link .zip](https://docs.google.com/uc?id=0B5_wYgbEk-GZZzNuQWVHVGhRMms&export=download) / [jars download link 7z](https://github.com/flipturnapps/minecraft/raw/f2c7060284bae5e26aab30611a84a52d2ebc86e9/yold-bukkit/jars.7z)


### 2) Install stuff
1. Install cygwin with everyting default, yes it looks scary but just click through
2. Install git and allow using windows command line (2nd option)
3. Look for cygwin64 on C drive root (and find it otherwise something broke)
4. Extract cygwin.zip to C root so that the file structure lines up
5. Ensure you have java (the next step will test that)
6. Extract jars into a temporary folder

### 3) Test installations
1. Open cygwin from start menu
2. Run Test code
```
java -version
git --version
python --version
```
All the results should be versions and not "bash: whatever not found"

### 4) Clone the repo and setup
1. ~~Make an empty folder where the server will live~~ Dont actually. Just know where you want the forlder to be.
2. Open cygwin
3. Run `cd /cygdrive/c/path/to/the/parent/folder` (use tab to autocomplete if typing is hard)
4. Run `git clone https://github.com/radtrophy/minecraft.git` (sorry I don't know if there is an easy way to copy/paste)
5. Run `ls` and look for similar files you see at [this page](https://github.com/rad-trophy/minecraft)
6. Minimize cygwin
7. **Cut** craftbukkit.jar from the temporary folder to *yourserverfolder/yold-bukkit*
8. Copy all the other files from the jars temporary folder to *yold-bukkit/plugins*

### 5) Test everything
1. Reopen cygwin
2. Ensure your working directory is */cygdrive/c/path/to/serverfolder*
3. Run `git status`
4. Look for similar output (see below)

![git output](https://docs.google.com/uc?id=0B5_wYgbEk-GZN2c3ZG8xTDAzZlE&export=download "git output")

Run `cd yold-bukkit`

Run `java -jar craftbukkit.jar`

Look familiar?
