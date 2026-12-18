# test-1

To store Git LFS objects in a separate local folder while keeping your normal Git remote,
set `lfs.url` to your target folder using the `file:///` prefix alongside `lfs.standalonetransferagent` configuration.

Git LFS expects the target directory to follow a standard bare-repository layout (`objects/` subfolder),
which you must initialize first.

## 1. Initialize the Separate LFS Folder

Create the target folder and initialize it as a bare Git repository so `lfs-standalone-file` has the exact
directory structure it expects to read and write LFS objects:

```bash
# Create and initialize the target folder on Windows
mkdir "C:/git"
git init --bare "C:/git"
```

## 2. Point Your Repository to the Separate Folder

Inside your working repository, configure `lfs.url` with forward slashes and three leading slashes (`file:///`),
and enable the standalone transfer agent:

```bash
# Point LFS to the separate local folder
git config --global lfs.url "file:///C:/git"

# Enable the built-in standalone file transfer adapter
git config --global lfs.standalonetransferagent lfs-standalone-file

# Disable HTTP lock checks (not supported on local folders)
git config --global lfs.locksverify false
```

*(Tip: If you want these settings committed to your repository so other local machines automatically use the same path,*
*add -f .lfsconfig after git config in the commands above and commit the .lfsconfig file).*

## 3. Verify and Test the Setup

### 3.1. **Check the resolved endpoint:** Run `git lfs env` and verify the `Endpoint=` line points directly to your separate folder:

    ```text
    Endpoint=file:///C:/git (auth=none)
    DownloadTransfers=basic,lfs-standalone-file
    UploadTransfers=basic,lfs-standalone-file
    ```

### 3.2. **Test a transfer:** Track a test file, commit it, and push to your normal Git remote (`origin`):

    ```bash
    git lfs track "*.png"
    git add .gitattributes src/test/resources/png/1.png
    git commit -m "Test separate LFS folder"
    git push
    ```

    Your Git commits will go to `origin`, while the binary file will be copied into `C:/git/lfs/objects/` folder.

## 4. Tested

### 4.1. Build Machine Level Steps

01. `mkdir "C:/git"`
01. `git init --bare "C:/git"`
01. `git config --global lfs.url "file:///C:/git"`
01. `git config --global lfs.standalonetransferagent lfs-standalone-file`
01. `git config --global lfs.locksverify false`
01. `git lfs env`

### 4.1. Project Level Steps

01. `git lfs track "*.png"`
01. `git add .gitattributes src/test/resources/png/1.png`
01. `git commit -m "Test separate LFS folder"`
01. `git push`
01. `cd ..`
01. `rm -rf exqudens-git-lfs-example`
01. `git clone https://github.com/exqudens/exqudens-git-lfs-example.git`
01. `cd exqudens-git-lfs-example`
01. `git show HEAD:src/test/resources/png/1.png`
01. check `github` -> `Account Settings` -> `Repositories` -> `exqudens-git-lfs-example`
