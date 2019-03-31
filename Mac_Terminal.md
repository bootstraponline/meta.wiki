# iTerm2 & ZSH on Mac

- Install [iTerm2 stable](http://iterm2.com/downloads.html)

- Install [solarized dark](http://ethanschoonover.com/solarized) iTerm colors.
  - `curl https://raw.github.com/altercation/solarized/master/iterm2-colors-solarized/Solarized%20Dark.itermcolors -o Solarized_Dark.itermcolors`
  - `iTerm2` → `Preferences...` → `Profiles` → `Colors` → `Color Presets...` → `Import`
  - After importing, manually select `Solarized Dark` from the drop down list.

- Instead of ZSH, alternatively use [agnoster on bash.](https://github.com/speedenator/agnoster-bash)

- Install [Oh My ZSH](https://github.com/robbyrussell/oh-my-zsh)
  - `sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"`

- Edit `~/.zshrc` and update:
  - `ZSH_THEME="agnoster"`
  - `DEFAULT_USER="your_username"`
  - `plugins=(git)`

- Install powerline font
  - `git clone https://github.com/powerline/fonts.git`
  - `cd fonts; ./install.sh`
  - `iTerm2` → `Preferences...` → `Profiles` → `Text` → `Change Font` → `Meslo LG M DZ Regular for Powerline`
    - Make sure to uncheck `Use a different font for non-ASCII text`. If this is checked, the Git symbols won't render correctly.

- Set default terminal
  - `Login shell` should launch zsh with no changes required.
  - If zsh isn't launched by default, change the value of `command` to `/bin/zsh`
  
<img src="https://cloud.githubusercontent.com/assets/1173057/19294062/88866f62-8ff7-11e6-8ecd-9d0632f6a2e5.png" width="50%" />

--

#### Custom alias

Open the `Command Palette` in [visual studio code](https://code.visualstudio.com/) then type `shell command` and click `Shell Command: Install 'code' command in PATH`

```
$ code ~/.oh-my-zsh/custom/custom.zsh
alias c="$HOME/code"
alias o="code --disable-extensions --reuse-window"
alias zshconfig="o \"$HOME/.zshrc\""
alias zshcustom="o \"$HOME/.oh-my-zsh/custom/custom.zsh\""
alias zshreload=". ~/.zshrc"
alias dd="rm -rf \"$HOME/Library/Developer/Xcode/DerivedData\""
alias ddo="open \"$HOME/Library/Developer/Xcode/DerivedData\""

mc() {
  mkdir "$@"
  cd "$@"
}
```

Set any custom exports in zshrc.

```
$ code ~/.zshrc
# Add brew bins to PATH
export PATH="/usr/local/bin:$PATH"
export PATH="/usr/local/sbin:$PATH"

export GOPATH="$HOME/go"
export PATH="$PATH:$GOPATH/bin"

export PATH="$PATH:`yarn global bin`"

export ANDROID_HOME="$HOME/Library/Android/sdk"
export PATH="$ANDROID_HOME/tools:$PATH"
export PATH="$ANDROID_HOME/tools/bin:$PATH"
export PATH="$ANDROID_HOME/platform-tools:$PATH"
export PATH="$ANDROID_HOME/build-tools/23.0.2:$PATH"

export GRADLE_OPTS="-Dorg.gradle.daemon=true"
export GRADLE_HOME="/usr/local/opt/gradle/libexec"

export JAVA_HOME=$(/usr/libexec/java_home)
```

# Install Java8 with brew

```
brew tap caskroom/versions
brew cask install java8
```

macOS CI servers may require a symlink

`sudo ln -sf $(/usr/libexec/java_home)/bin/java /usr/bin/java`

# Install Ruby with brew

```
brew install ruby

PATH="$(brew --prefix ruby)/bin:$PATH"

gem update --system --no-document
gem install --no-document bundler fastlane cocoapods
```

Skip documentation on gem install

Open `~/.gemrc` and add

```
gem: --no-document
```

--

[ZSH Git Cheat Sheet](https://github.com/robbyrussell/oh-my-zsh/wiki/Cheatsheet)

ZSH shortcuts:

- Ctrl + U = Clear
- Ctrl + A = Go to start
- Ctrl + E = Go to end
- ⌥← = Back one word (option + left arrow)
- ⌥→ = Forward one word (option + right arrow)

#### Add word jumping to iTerm2
Configure left ⌥ to act as `+Esc` then add Escape codes for `⌥←` and `⌥→`

<img width="472" alt="word_jump_left" src="https://cloud.githubusercontent.com/assets/1173057/14946799/73a604b2-0ff6-11e6-9843-a51802a2c661.png">
<img width="420" alt="word_jump_right" src="https://cloud.githubusercontent.com/assets/1173057/14946797/6fdfd150-0ff6-11e6-8dd7-f3e31f10eeb8.png">

--

Set working directory

`Preferences → Profile → General → Working directory.... → Advanced Configuration`

- `Working Directory for New Windows` → `~/code`
- `Working Directory for New Tabs` → Reuse previous session's directory

--

General usage tip

- Store code in `~/code`. `Make Alias` on desktop so it's easy to reach via Finder.

--

Jump directly to a location in a path

- `Option + Click`

--

History info

- `cat ~/.zsh_history`
- `history`
