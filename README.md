# iTerm2 Preferences

This repository stores iTerm2 configuration managed with GNU Stow.

## Setup

### 1. Requirements
Ensure you have `stow` installed:
```bash
brew install stow
```

### 2. Deployment with Stow
Clone this repository to your projects directory and run stow from the repository root:
```bash
# Assuming the repo is cloned to ~/projects/dotfiles/iterm-preferences
cd ~/projects/dotfiles/iterm-preferences
stow -t ~ -d stow iterm2
```
This will create a symlink at `~/.config/iterm2/com.googlecode.iterm2.plist` pointing to the file in this repository.

### 3. Automated Configuration
Run these commands to tell iTerm2 to load settings from the custom folder:

```bash
# 1. Point to the folder where com.googlecode.iterm2.plist is located
defaults write com.googlecode.iterm2 PrefsCustomFolder -string "~/.config/iterm2"

# 2. Enable loading settings from this custom folder
defaults write com.googlecode.iterm2 LoadPrefsFromCustomFolder -bool true
```

### 4. Verify in iTerm2
To confirm the settings are active:
1. Open iTerm2.
2. Go to **Settings** (`Cmd + ,`).
3. Select the **General** tab -> **Settings** sub-tab.
4. Verify the path and "Load settings" checkbox as shown below.

![iTerm2 Settings Configuration](images/settings.png)

## Maintenance
Since iTerm2 is configured to save changes automatically to the custom folder, any changes you make in the UI will update the `.plist` file in this repository. You can then commit and push these changes.
