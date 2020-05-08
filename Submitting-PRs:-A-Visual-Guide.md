For those who have never used Github and have a hard time understanding technical guides, here is a step by step guide for you!

## Contents
* [Creating a fork](#creating-a-fork)
* [Clone to Sourcetree](#clone-to-sourcetree)
* [Committing edits](#committing-edits)
* [Create a Pull Request](#create-a-pull-request)

## Creating a fork

First, you need to `Fork` the repository (repo for short).  What this does is create a copy of the files you can edit and download to your PC.

![An image showing the main page of the PPJA repo.  The fork button is circled in red to demonstrate its location](https://cdn.discordapp.com/attachments/241795717545328640/654392830717853696/unknown.png)

Choose to fork to your account.  If you have more than one, choose the one you want to use!

![An image of the "fork to" screen, showing minervmaga's account](https://cdn.discordapp.com/attachments/241795717545328640/654393014814507019/unknown.png)

It may take some time for the fork to complete.  The larger the repository, the longer it will take.

![The loading screen when a fork is being created](https://cdn.discordapp.com/attachments/241795717545328640/654393460102791179/unknown.png)

Once it is finished forking, you will be automatically brought to your fork.  You can choose to either edit directly on Github, download a zip file, or `clone` the repo using a manager program.  We will show you how to use Sourcetree, the program recommended for SDV.

![Showing the "clone or download" button, with the "copy to clipboard" and "download zip" buttons circled in red and blue, respectively](https://cdn.discordapp.com/attachments/241795717545328640/654393654508650507/unknown.png)

If you already have a forked repo that is behind in commits. See [this guide](https://github.com/KirstieJane/STEMMRoleModels/wiki/Syncing-your-fork-to-the-original-repository-via-the-browser) on how to update your fork.

## Clone to Sourcetree

Download [Sourcetree](https://www.sourcetreeapp.com/) and install following [the SDV wiki's instructions](https://stardewvalleywiki.com/Modding:Open_source#First-time_setup).  Once the app is open, add a repository and choose clone from the menu.  Paste the URL you copied earlier into the first box.  The rest of the fields will auto-complete for you.  Then click `Clone` at the bottom.

![Sourcetree clone repository screen, with information for minervamaga's fork of PPJA shown](https://cdn.discordapp.com/attachments/241795717545328640/654393955638706206/unknown.png)

## Committing edits

Now you have a copy of the repo on your computer to edit!  If you switch to `File Status` on the left, you should get a blank screen with an option to open the folder in File Explorer.  Make any changes you want to the files, then go back to Sourcetree to start merging them.

![Image of blank File Status screen with "Open in File Explorer" button](https://cdn.discordapp.com/attachments/241795717545328640/654402428707536926/unknown.png)

![File explorer, open to the PPJA fork, with a modified folder highlighted](https://cdn.discordapp.com/attachments/241795717545328640/654395577215221770/unknown.png)

After making your changes to the files, Sourcetree will automatically detect changes and list the affected files.  Choose `Stage all` to move all files from `unstaged` to `staged`.  This means they are ready to be merged into your Github repo.

![Showing "stage all" button and a list of changed files](https://cdn.discordapp.com/attachments/241795717545328640/654395503794061312/unknown.png)

Once staged, you can add a comment showing what changes you made to the files.  For PPJA, please list which pack you are editing and if adding a translation, which language.  Check the `Push changes immediately to origin/master` box near the bottom of the screen.  You are now ready to `Commit`!  The check box will automatically upload the files to Github when checked, removing the need for extra steps.

![A large image of the Sourcetree window.  The "File status" section is highlighted and open on the screen, with the tab circled in red and labeled "1".  Many staged files are shown in the window.  Another circle labeled with "2" is over the comment box and push check box.  A third circle with the number "3" is drawn over the commit button](https://cdn.discordapp.com/attachments/241795717545328640/654395952899293194/unknown.png)

If done correctly, you'll see a new point in the timeline under the `History` section.

![A new point added to the history timeline with our commit we just made](https://cdn.discordapp.com/attachments/241795717545328640/654396400838377492/unknown.png)

## Create a Pull Request

Now it is time to create the pull request (PR).  Open the original PPJA repository in your browser and choose the `Pull Requests` tab.

![The PPJA repo with the "Pull Requests" tab open](https://cdn.discordapp.com/attachments/241795717545328640/654397656633835530/unknown.png)

There's a nice green button to create a `New Pull Request`.

![Image of PR tab, with the button in question](https://cdn.discordapp.com/attachments/241795717545328640/654397733846777876/unknown.png)

Because you need to make your own copy of the repo to edit, you'll need to choose `compare across forks`.  You can then choose your repo from the dropdown.  Click the `Create pull request` button after choosing your repo.

![Image showing a pull request being created from the minervamaga fork of PPJA](https://cdn.discordapp.com/attachments/241795717545328640/654397907922845707/unknown.png)

Now make a comment about what the PR is for, along with a title.  Try to be descriptive, just as you were in the commit comment!  Complete the PR by clicking the `create pull request` button at the bottom.

![Creating a pull request for PPJA, with the subtitle of "Farmer to Florist - Example".  The comments say "example commit for guide"](https://cdn.discordapp.com/attachments/241795717545328640/654398144196640768/unknown.png)

If you are successful, your PR will receive a number and show the number of commits you have made.  You can continue to add commits and update the PR until it is closed or accepted.

![An example of a successfully completed PR](https://cdn.discordapp.com/attachments/241795717545328640/654398296743477269/unknown.png)

One of the team leads will review the request and approve or deny it.  We can also leave a comment requesting further changes, so make sure to check the page or your emails for any updates.  You may delete the fork if you wish after a PR is accepted, or keep it for future use.

![A closed PR with a comment attached.](https://cdn.discordapp.com/attachments/241795717545328640/654398498749415433/unknown.png)

Congratulations, you successfully submitted a PR!  See our [[guidelines for translations|Submitting-a-Translation]] as well.