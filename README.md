# cursor-setup-assignment
A simple setup project using Cursor IDE with Claude Code, Codex, and GitHub for beginners.

Tools Installed:
Cursor IDE, Claude Code Extension, Codex Extension, GitHub, Git

Steps Completed:

1. Installed Cursor IDE

I visited the official Cursor IDE website and downloaded the Windows installer. After downloading, I completed the installation and successfully launched the application.

2. Installed Claude Code Extension in Cursor

I opened the Extensions panel in Cursor IDE and searched for the "Claude Code" extension. I installed the extension and logged into my account to enable AI coding assistance features.

3. Installed Codex Extension in Cursor

I accessed the Extensions marketplace in Cursor IDE again and searched for the "Codex" extension. I installed the extension and successfully completed the authentication process.

4. Created a GitHub Account

I visited GitHub and created a personal account to manage repositories and version control for the project.

5. Created a Public GitHub Repository

I created a new public repository named "cursor-setup-assignment" and initialized it with a README.md file to document the setup process and project details.

6. Installed Git and Configured Version Control

I downloaded and installed Git from the official Git website. Then, I configured Git locally to enable repository cloning, commits, and syncing with GitHub.

7. Cloned the GitHub Repository into Cursor IDE

I copied the repository URL from GitHub and used the "Git: Clone" feature in Cursor IDE to clone the repository to my local machine.

8. Updated the README.md File

I edited the README.md file to include:

* List of tools installed
* Detailed setup steps completed
* Problems encountered during installation
* Solutions used to resolve those issues

9. Committed Changes Using Git

I opened the integrated terminal in Cursor IDE and used Git commands to stage and commit all project changes with a proper commit message.

10. Pushed the Repository to GitHub

I pushed the local repository changes to the remote GitHub repository using Git commands and verified that the updated files were visible online.

Issues Faced and Solutions

1. Git Was Not Installed

Solution:  
I downloaded and installed Git from the official Git website:  
https://git-scm.com/install/windows

Challenges I. How I Solved Them

2. Git Command Was Not Working

The Problem:

When I tried to use Git commands like

```git init```

my terminal gave me an error message that said

'git' is not recognized as an external command

What Was Causing This:

I realized that Git was either not installed properly or the path to the Git installation was not added to my Windows settings.

How I Fixed It:

* I. Installed Git from the official Git website.

* I added the path to the Git installation to my Windows settings manually.

* I restarted my Cursor IDE and terminal after installation.

* I checked to see if Git was working by using

git --version and it 

3. Unable to Change System Settings

The Problem:

When I tried to add Git to my system settings I could not save my changes because I did not have permission.

What Was Causing This:

I needed to be an administrator to make changes to my system settings.

How I Fixed It:

* I added the path to Git in the "User Variables" section of the "System Variables" section.

* I restarted my Cursor IDE after making the changes.

* This allowed me to use Git commands without needing to be an administrator.

4. Git Repository Was Created in the Wrong Folder

The Problem:

When I used the command

Git started tracking all sorts of system files that I did not want it to track, like

* AppData

* Chrome Cache

* Windows files

I also got a lot of warning messages in my terminal.

 What Was Causing This:

I had accidentally created my Git repository in the folder, which was

“C:\Users\TANI" instead of my project folder.

How I Fixed It:

* I deleted the Git folder from my user directory.

* I opened my project folder in Cursor IDE, which is “C:\Users\TANI\. cursor\cursor-setup-assignment”
* I created a new Git repository in the correct folder using
“git init” This stopped Git from tracking all those system files that I did not want it to track.

5. Git Commit Identity Error

 The Problem:

When I tried to commit my changes Git gave me an error message that said

“Please tell me who you are."

What Was Causing This:

I had not told Git who I was, which means I had not set up my Git username and email.
How I Fixed It:

I set up my Git username and email using

git config --global user.name "Sayantani De"

git config --global user.email "your-email@example.com"

After I did this I was able to commit my changes without any problems.

6. GitHub Authentication and Upload Process

The Problem:

I was confused about how to connect my repository to GitHub and upload my files.

 What Was Causing This:

I had not connected my repository to my GitHub repository.

How I Fixed It:

* I added the link to my GitHub repository using

git remote add origin REPOSITORY_LINK

* I renamed my branch to "main" using
git branch -M main

* I uploaded my files to GitHub using

git push -u origin

* I logged in to my GitHub account through my browser to complete the authentication process.
