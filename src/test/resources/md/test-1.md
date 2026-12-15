To store Git LFS objects in a separate local folder while keeping your normal Git remote,
set `lfs.url` to your target folder using the `file:///` prefix alongside `lfs.standalonetransferagent` configuration.

Git LFS expects the target directory to follow a standard bare-repository layout (`objects/` subfolder),
which you must initialize first.

**1. Initialize the Separate LFS Folder**

Create the target folder and initialize it as a bare Git repository so `lfs-standalone-file` has the exact
directory structure it expects to read and write LFS objects:

```powershell
# Create and initialize the target folder on Windows
mkdir D:\lfs-storage
git init --bare D:\lfs-storage
```

**2. Point Your Repository to the Separate Folder**

Inside your working repository, configure `lfs.url` with forward slashes and three leading slashes (`file:///`),
and enable the standalone transfer agent:

```powershell
# Point LFS to the separate local folder
git config lfs.url "file:///D:/lfs-storage"

# Enable the built-in standalone file transfer adapter
git config lfs.standalonetransferagent lfs-standalone-file

# Disable HTTP lock checks (not supported on local folders)
git config lfs.locksverify false
```

*(Tip: If you want these settings committed to your repository so other local machines automatically use the same path,*
*add -f .lfsconfig after git config in the commands above and commit the .lfsconfig file).*

**3. Verify and Test the Setup**

01. **Check the resolved endpoint:** Run `git lfs env` and verify the `Endpoint=` line points directly to your separate folder:

    ```text
    Endpoint=file:///D:/lfs-storage (auth=none)
    DownloadTransfers=basic,lfs-standalone-file
    UploadTransfers=basic,lfs-standalone-file
    ```

02. **Test a transfer:** Track a test file, commit it, and push to your normal Git remote (`origin`):

    ```powershell
    git lfs track "*.bin"
    git add .gitattributes test.bin
    git commit -m "Test separate LFS folder"
    git push origin main
    ```

    Your Git commits will go to `origin`, while the binary file will be copied into `D:\lfs-storage\lfs\objects\` folder.
