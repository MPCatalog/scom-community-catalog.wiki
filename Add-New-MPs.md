# Contributing new MPs to the catalog

Contributing to the catalog is fairly simple - there is some setup the very first time if you have not already got a Git client installed, but ultimately you can use any text editor and git client you like to submit changes.  If you contribute to other open source projects you probably already have these tools, and if not after following the guide below you will be!

## Getting setup

The below steps assume that you are developing on a Windows environment, with the PowerShell module [Pester](https://github.com/pester/Pester) installed. Pester was shipped with Windows 10 so should already be installed on your environment, but if you are on an earlier version, you can still install it either with Chocolaty or via `Install-Module Pester` if you are on PowerShell 4 or higher.

If you are using a non-windows machine, both Git and Visual Studio code are cross-platform and have OSX and Linux clients. You also do not need to use Visual Studio Code, this is just a suggested editor as it has good Git, PowerShell and task support built-in.

### Setup Git

1. Install Git for Windows by browsing to <https://git-scm.com/download/win> - download automatically starts.
1. Stick with all default options during the install
1. Sign up for a GitHub account if you do not already have one at <https://github.com/>
1. Open command prompt, PowerShell, or Git Bash and type the following two commands to set your global git display name and email address.  The email address should match the one used for your Github account
    * `git config -–global user.name "Jane Doe"`
    * `git config -–global user.email "jane.doe@contoso.com"`
1. Browse to the MP Catalog repository (<https://github.com/MPCatalog/scom-community-catalog>), and click the Fork button to create your copy of the repository

### Install Visual Studio Code

1. Install Visual Studio Code from <https://code.visualstudio.com/Download> and click on the windows button.

### Download your repository locally

1. Browse to your fork and click the _Clone or Download_ button, then hit the copy button.
1. In code, open the cmd palette by pressing F1 and then enter `git clone` and press enter.
1. Paste the URL to your git repo you have just copied, then hit enter
1. Enter a short path from the root of your drive to house your local copy, such as c:\repos\
1. (Optional) Select yes to open the newly created repo.

### Setup working environment

1. Press F1 to open the cmd Palette and start typing `ext show workspace recommended extensions`, hit enter once the command is selected
1. Install the four extensions shown, if you do not already have them.  Restart VSCode once they are all installed if required.
1. Press F1 and type `Tasks` and select _Tasks: Run Task_.  Select _Add MPCatalog/scom-community-catalog as upstream remote_.

### Optional steps

* While tests do work with v 3.4.0 of [Pester](https://github.com/pester/Pester), you should update the module using `Install-Module pester -Scope CurrentUser -Force -SkipPublisherCheck`

## Adding a new Management Pack

### Create a branch to make changes on

Working on a separate branch allows you to cleanly submit multiple changes to catalog at the same time, and have them processed as individual changes.  It also makes dealing with conflicts easier should a change in the upstream catalog repository conflict with the changes you are trying to make.

1. Ensure you are starting on the Master branch (you should be already if freshly installed) by checking the current branch name in the bottom left corner of Visual Studio Code.
    * If not, click the branch name and select `master` from the list of branches.
1. Press F1 and type `Pull From...` and after hitting enter select `upstream` and then type `master` when prompted for a branch to synchronize your local copy with any changes that may have been made to the catalog.
    * **(Optional):**  Update your online copy of your repo by hitting F1 and typing `Push` or click the icon to the right of the branch name at the bottom left corner of code.
1. Hit F1 and type `git checkout to..` and hit enter.  Select `Create new branch` and give it a descriptive name, such as _yourinitials-AddMP-Name_.

### Run the Helper or manually add files

There are two ways to add new management packs to the catalog - you can either create the necessary files and update the index manually, or, you can run the *JsonHelper.ps1* PowerShell script to enter information into prompts and have the script create the files for you.

#### Using the JsonHelper.ps1 Script

1. In Visual Studio code, press F1 and type `Run Task`, and select _Tasks: Run Task_.
1. From the dropdown list, select `Add Management pack` and hit enter to start the helper script.
1. The script will prompt you for each piece of information required.  At a minimum you must know the management pack's systemname (the name of the MP file without a file extension) and if it is free or paid for (all other information can be skipped and added later.
1. Once complete, the script will create a folder with the appropriate contents, add a details.json file and update the index accordingly.
1. You can review your changes by clicking the _Source Control View_ icon (third one down on the top right sidebar) or pressing `Ctrl+Shift+G`.

#### Manually

To update manually, you will need to create a new folder matching the management pack's System name, and add a [details.json](https://github.com/squaredup/scom-community-catalog/wiki/Management-Pack-Detail-JSON) file, and update the [Index.json](https://github.com/squaredup/scom-community-catalog/wiki/Management-Pack-Index-JSON) with the management pack.  Checkout the linked wiki pages for details, or look at an existing pack as an example.

### Test your changes using the built-in test scripts

1. To test your changes, hit F1 and type `build task` and select `Tasks: Run Build Task` or press `Ctrl+Shift+B`.
1. The Pester scripts will now run against the entire repository and validate your changes.  The _Terminal_ window should appear in the lower half of the screen and detail its progress. Once complete, you can review the output there or look at the _Problems_ window (`Ctrl+Shift+M`).

*Note:* There is also a task for testing an individual pack, which can be run by selecting `Tasks: Run Test Task` with the _details.json_ file open.

While you can submit a PR with failing tests, it is unlikely to be accepted by the moderation team without further changes.  If a test is failing and you are unsure how to resolve it, submit an issue on Github or ask for help in the PR.

### Publish changes and create a Pull request

Once you have saved your changes on your local file system, you will need to commit those into version control and then push them to GitHub, so that they are visible publicly online.  Finally, you can create a Pull Request in the MPCatalog repository to request the moderation team pull your changes into the master copy and make them live.

1. If you are not already in the _Source Control_ view, click the _Source Control View_ icon (third one down on the top right sidebar) or press `Ctrl+Shift+G`.
1. Review each of your changes by left clicking on each file.  If you are happy with the changes, click the plus button next to the file to stage it.
1. Once you have reviewed all changes, enter a descriptive message into the text box (such as `Adding MP XYZ`) and hit `Ctrl+Enter` or click the checkmark to commit.
1. The changes are now stored in your local git repository.  To publish them online, hit F1 and type `push` and select `Git: Push`.
1. Finally, browse to the [pull requests](https://github.com/MPCatalog/scom-community-catalog/pulls) page on the MPCatalog repository, and click the _New Pull Request_ button.
1. Click the _Compare across forks_ link, and then set the base fork to _MPCatalog/scom-community-catalog_ master, and the head to your fork and the name of the branch you created earlier.
1. Click the _Create Pull Request_ button again, enter a descriptive name and fill out the PR description.  When you are all set, click on _Create Pull Request_ one final time to raise your PR.

Once the automated tests have run (and passed) a member of the moderation team will review the PR and either suggest questions or approve the PR, merging your changes into the catalog.  Congratulations!