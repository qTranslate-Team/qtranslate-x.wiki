To contribute with your translation of this plugin, you first need to setup **your own Fork of qTranslate-X**.  
Every contributions you make are within your own fork and later sended to qTranslate Team.

You can now start to contribute by either **creating a new** fork or by using your **already existing** qTranslate-X Fork.

**Please choose your option below:**
* [Create New Fork](https://github.com/qTranslate-Team/qtranslate-x/wiki/Fork-qTranslate-X#create-new-fork)
* [Use Existing Fork](https://github.com/qTranslate-Team/qtranslate-x/wiki/Fork-qTranslate-X#use-existing-fork)

***

# Create New Fork #

### 1. Fork the repository ###

Fork your own copy of qTranslate-X to your account by pressing the **Fork** button in the top of [qTranslate-X GitHub page](https://github.com/qTranslate-Team/qtranslate-x).  

<div align="right" ><img src=https://help.github.com/assets/images/help/repository/fork_button.jpg height=74 /></div>

Your fork now exists in:  
`https://github.com/YOUR-USERNAME/qtranslate-x`


### 2. Clone to your computer ###

Clone your fork to your computer by pressing **Clone in Desktop** button.  
<div align="right"><img src=https://help.github.com/assets/images/help/repository/clone_in_mac.jpg height=196 /></div>


### 3. Configure Git to sync your fork with the original qTranslate-X ###

When you fork qTranslate-X in order to add/update translations or to propose changes to the original repository, you should configure Git to pull changes from the original, or *upstream*, repository into the local clone of your fork.

You can do this now or you can do this later as explained in [Use Existing Fork](https://github.com/qTranslate-Team/qtranslate-x/wiki/Fork-qTranslate-X#use-existing-fork)


#### Start translating ####
Your fork is set, the files should be accessible in your computer and you are now ready to start translating qTranslate-X.

Next: [Translate →](https://github.com/qTranslate-Team/qtranslate-x/wiki/Translate)

***

# Use Existing Fork #

If you already have your own Fork, before you start to translate you need to garantee that your fork is up to date with the latest version of qTranslate-X.

### 1. Configure Git to sync your fork with the original qTranslate-X ###
This first configuration can be done as soon as you create the fork and it's necessary to keep your forked repository updated and synced with the original.

Below are the **5** steps to keep your fork updated.  
The step **1** is only needed once, and you can do it as soon as you clone your fork to your computer. In your local clone of qTranslate-X, you can add the original GitHub repository as a **remote**.

Then you can fetch all the branches from that *upstream* repository, and rebase your work to continue working on the upstream version. In terms of commands that might look like:

Whenever you want to continue your translation, you should follow steps from **2** to **5** in order to sync your clone with original qTranslate-X repository.

> 1. Add the remote, call it *upstream*, you only need to do this is once:  
> `git remote add upstream https://github.com/qTranslate-Team/qtranslate-x.git`

> 2. Fetch all the branches of that remote into remote-tracking branches, such as upstream/master:  
> `git fetch upstream`

> 3. Make sure that you're on your *master* branch:  
> `git checkout master`

> 4. Rewrite your master branch so that any commits of yours that aren't already in upstream/master are replayed on top of that other branch:  
> `git rebase upstream/master`

> 5. Push your rebased branched to your own forked repository on GitHub:  
> `git push -f origin master`



#### Start translating ####
Your fork is synced, the files should be accessible in your computer and you are now ready to update your translation of qTranslate-X.

Next: [Translate →](https://github.com/qTranslate-Team/qtranslate-x/wiki/Translate)

***

#### GitHub Resources ####
* [Fork A Repo](https://help.github.com/articles/fork-a-repo/)
* [Collaborating](https://help.github.com/categories/collaborating/)
* [Syncing a fork](https://help.github.com/articles/syncing-a-fork/)
* [Contributing to Open Source on GitHub](https://www.sammyk.me/how-to-contribute-to-an-open-source-project-on-github) by [Sammy Kaye Powers](https://www.sammyk.me/)