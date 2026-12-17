# Running on Windows

The Windows executable is built with the Microsoft Visual C++ toolchain and needs the Visual C++ runtime
DLLs `VCRUNTIME140.dll` and `VCRUNTIME140_1.dll`. A fresh Windows installation does not always have them.
Without them the executable does not start and Windows shows this message:

![System Error: The code execution cannot proceed because VCRUNTIME140.dll was not found](images/windows-missing-runtime.png)

The runnable jar needs no extra DLLs, only Java 25 or
newer, see [Running Hedgehog](Running-Hedgehog).

## Step by step

1. Open PowerShell. Press the Windows key, type `powershell` and press Enter.
2. Install the Visual C++ runtime with winget, which ships with current versions of Windows 10 and 11:

   ```
   winget install --id Microsoft.VCRedist.2015+.x64 -e
   ```

   Accept the source agreements if winget asks, and approve the administrator prompt. When winget reports
   that the package is already installed, the DLLs are present and you can go on. Where there is no
   winget, download [vc_redist.x64.exe](https://aka.ms/vs/17/release/vc_redist.x64.exe) from Microsoft and
   run it.
3. Restart the computer if the installer asks for it.
4. Download `hedgehog-<version>-win64.exe` and its `.asc` signature from the
   [releases page](https://github.com/unigrid-project/hedgehog/releases) into one folder. Check the download
   as described in [Running Hedgehog](Running-Hedgehog#check-the-download).
5. In PowerShell, go to that folder and print the help:

   ```
   cd $HOME\Downloads
   .\hedgehog-<version>-win64.exe --help
   ```

   Hedgehog prints its banner and the list of commands:

   ![PowerShell showing the Hedgehog help output](images/windows-help.png)

6. When Windows SmartScreen warns about an unknown publisher, choose More info, then Run anyway.
7. Start the node with `.\hedgehog-<version>-win64.exe daemon` and allow it through Windows Defender
   Firewall when it asks, so that other nodes can reach it.

Node data lives under `%APPDATA%\Unigrid\Hedgehog`.
