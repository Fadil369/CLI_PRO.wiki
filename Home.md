Welcome to the CLI_PRO wiki!
to install the necessary technologies using only the command line:
1. Install Git

Download Git:
Invoke-WebRequest -Uri "https://github.com/git-for-windows/git/releases/download/v2.42.0.windows.1/Git-2.42.0-64-bit.exe" -OutFile "git-installer.exe"

THEN run the installer:
Start-Process -FilePath ".\git-installer.exe" -ArgumentList "/SILENT" -Wait

Then Verify Installation:
git --version



2. Install Python
Download Python:
Invoke-WebRequest -Uri "https://www.python.org/ftp/python/3.11.5/python-3.11.5-amd64.exe" -OutFile "python-installer.exe"

Then Run the Installer:
Start-Process -FilePath ".\python-installer.exe" -ArgumentList "/quiet InstallAllUsers=1 PrependPath=1" -Wait

Verify Installation:
python --version


3. Install Docker
Download Docker Desktop:
Invoke-WebRequest -Uri "https://desktop.docker.com/win/stable/Docker%20Desktop%20Installer.exe" -OutFile "DockerDesktopInstaller.exe"

Then Run the Installer:
Start-Process -FilePath ".\DockerDesktopInstaller.exe" -ArgumentList "install" -Wait

Verify Installation:
docker --version



4. Install Docker Compose
Docker Compose is included with Docker Desktop, so no separate installation is needed.


5. Install Nginx
Download Nginx:
Invoke-WebRequest -Uri "https://nginx.org/download/nginx-1.24.0.zip" -OutFile "nginx.zip"

Extract the Files:
Expand-Archive -Path "nginx.zip" -DestinationPath "C:\nginx"

Then Run Nginx:
Start-Process -FilePath "C:\nginx\nginx-1.24.0\nginx.exe"

6. Install Make (Optional)
Download Make:
Invoke-WebRequest -Uri "http://gnuwin32.sourceforge.net/downlinks/make-bin-zip.php" -OutFile "make.zip"

then Extract the Files:
Expand-Archive -Path "make.zip" -DestinationPath "C:\make"

Add Make to PATH:
[System.Environment]::SetEnvironmentVariable("Path", $env:Path + ";C:\make\bin", [System.EnvironmentVariableTarget]::Machine)

Verify Installation:
make --version



. Install VS Code
Download VS Code:
Invoke-WebRequest -Uri "https://update.code.visualstudio.com/latest/win32-x64/stable" -OutFile "VSCodeSetup.exe"

Then Run the Installer:
Start-Process -FilePath ".\VSCodeSetup.exe" -ArgumentList "/silent" -Wait




 Install Python Packages:
Create a Virtual Environment:

Activate the Virtual Environment:

Install Required Packages:
python -m venv venv


Activate the Virtual Environment:
.\venv\Scripts\Activate

Install Required Packages:
pip install -r requirements.txt


Now we securely installed the necessary technologies on our local machine using only the command line.

Enjoy
