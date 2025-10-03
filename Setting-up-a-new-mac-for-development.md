Obviously this repo is designed to make my terminal experience more enjoyable, and I utilize primarily when setting up a new machine for work. However, there are a few things that must be done before I can make use of it.

1. Configure keyboard, touchpad and mouse settings
1. Download and install [iTerm2](https://www.iterm2.com/). Go to Preferences -> Profiles -> Command -> and set it to Custom Shell with `bash`.
  * Change the settings under profiles to use Custom Shell "bash"
1. The .bashrc assumes homebrew is installed, so go get it [here](https://brew.sh/)
1. Obviously I can't use any of this stuff if I can't clone the repo. So, in order to that I'll need to connect local git to github:
    * Install git via Xcode (prompted this by simply trying to run the git clone command in terminal)
    * To use git-completion you may have to `brew install git`. This may make the above step redundant, so worth a try next time to only do this step.
    * Add my new email address to Github profile
    * Generate a new ssh key for the machine and [connect it to github](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)
1. Install [bash completion](https://www.simplified.guide/macos/bash-completion) while you're at it
1. The .bashrc also expects you to have [nvm](https://github.com/creationix/nvm) installed, so do that
1. Clone the repo, run the install command in the readme
1. Source the bashrc (easiest by closing and reopening terminal window), should be gtg

Note: the git completion *should* work out of the box, but if not, install it manually 