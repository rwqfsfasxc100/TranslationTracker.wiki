Once you've familiarized yourself with Translation Tracker, you should be ready to make a PR and add translations.

I personally recommend using the GitHub Desktop app, and is what I'll be using for this guide to make it easier to understand (a download for it can be found here: [https://desktop.github.com/download/](https://desktop.github.com/download/) ), however it should still work with Git and anything similar.

# Cloning the Mod's Repository

This step is a one-time requirement, as it gives you access to a copy of the mod repository to make edits to the translations.

First, go to the mod repository that you're looking to help translate. You'll want to find the `Fork` button on the top right hand side of the page. Going to that page should show a page with a few options, but you'll not be modifying any of these. Create the fork and wait for it to finish.

<img width="1024" height="143" alt="image" src="https://github.com/user-attachments/assets/febda47a-8ab1-404a-976e-f1cf7fb58bda" />

<img width="900" height="667" alt="image" src="https://github.com/user-attachments/assets/a20a908b-a702-4574-97d2-33cbfbbbf8f3" />


After forking, head to the GtiHub Desktop app and make sure you're signed in. You'll want to select the `Current Repository` button on the top left. It will look a little different as I've already got a repository setup, but the functionality is the same. You'll want to then press `Add` and then `Clone repository`.

<img width="328" height="120" src="https://github.com/user-attachments/assets/95ab4856-c0d8-4151-99d0-f404 />
<img width="487" height="158" src="https://github.com/user-attachments/assets/6673a28a-d8b3-49de-bc82-af86c19037cf" />
1c002b6e" />

Once opening the clone page, your fork should show up in the list (if not, press the refresh button to reload it). Select the repository, and make sure you have a directory setup to store the repositories (I personally have it setup to `D:\Repositories`, but it can be anywhere), and then clone the repository. 

<img width="577" height="573" alt="image" src="https://github.com/user-attachments/assets/b72ad694-8117-4fec-8398-d3ac07afda15" />

It will show a panel asking how you'll be using the repository, and you'll want to make sure it's set to `To contribute to the parent project`, as this will make sure PRs target the mod.

<img width="550" height="454" alt="image" src="https://github.com/user-attachments/assets/d8d244d1-b671-4e2b-9213-a661d259c8ea" />

This should let you make changes in future, and will not need to be done again.

# Making changes and the PR

Once you've got the repository cloned, open Translation Tracker, import the repository's translations, and locate the mod's `REPLACE_TRANSLATIONS.gd` file. If the mod doesn't have one, ask the mod's creator to set it up or ask in the Discord for it to be done for your PR, and from here you can make any changes you need to make. 

Once you're done, export the file and override the old `REPLACE_TRANSLATIONS.gd` file, which it will ask you to double check when replacing. Head back to the GitHub Desktop application, and make the commit for the updated translation. I'd recommend writing down what you did, but whether that's required it up to the mod author's style guide. Once you've committed, and are happy with it, push the changes to the repository.

<img width="1024" height="461" alt="image" src="https://github.com/user-attachments/assets/7027cdfe-3ed6-442e-bb96-94c906adcb03" />

<img width="765" height="287" alt="image" src="https://github.com/user-attachments/assets/e443b25d-ae25-4d85-ad6f-5759687ef0f6" />

After pushing your changes, go back to your fork's repository page, and select the `Pull requests` tab and create a new pull request. It will show a menu where you can review the changes made, which you should continue and press `Create pull request`.

<img width="1024" height="116" alt="image" src="https://github.com/user-attachments/assets/0eabf886-221c-4059-a526-94605fa6d243" />

<img width="1024" height="400" alt="image" src="https://github.com/user-attachments/assets/54a8d913-62fa-4638-bf75-a7ab40293b85" />

On the final screen, you should write up what you've done and what changes you've made, and once you're happy with it you should be able to create the pull request.

<img width="1024" height="416" alt="image" src="https://github.com/user-attachments/assets/07736331-be23-441b-8f79-7eb570473097" />
