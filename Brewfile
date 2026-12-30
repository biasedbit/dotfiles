# --- CLI/system tools

# Reinstall system tools with brew, in order to get recent versions.
brew 'zsh'
brew 'git'
brew 'tmux'

# Required system libraries.
brew 'libyaml' # rubybuild assumes this exists.

# Handle the rest of the tools/runtimes with mise.
brew 'mise'

# Containers: colima is the runtime (depends on lima), the rest is docker's cli.
brew 'colima'
brew 'docker'
brew 'docker-buildx'
brew 'docker-compose'
brew 'docker-credential-helper'

# mise has no macos build of btop.
brew 'btop'

# --- Apps
cask_args appdir: '/Applications'
cask 'iterm2'
cask 'google-chrome'
cask 'fork'
cask 'google-drive'
cask 'sublime-text'
cask 'visual-studio-code'
cask 'tailscale-app'
cask 'betterdisplay'
cask 'rectangle'
cask 'appcleaner'

# --- Fonts
cask 'font-sauce-code-pro-nerd-font'
cask 'font-jetbrains-mono-nerd-font'
