# Documentation

## Installation de Zsh et OhMyZsh

```bash
# 1. Montrer terminal actuel
 echo $SHELL

# 2. Mettre à les paquets linux
 sudo apt update && sudo apt upgrade

# 3. Install Zsh depedencies
 sudo apt install git && sudo apt install wget

# 4. Install fonts Powerline
 sudo apt-get install powerline fonts-powerline

# 5. Terminer l'installation fonts powerline
 sudo mkdir /usr/local/bin/powerline
 sudo git clone https://github.com/powerline/powerline.git /usr/local/bin/powerline/
 sudo wget https://github.com/powerline/powerline/raw/develop/font/PowerlineSymbols.otf -O /usr/share/fonts/PowerlineSymbols.otf
 sudo wget https://github.com/powerline/powerline/raw/develop/font/10-powerline-symbols.conf -O /etc/fonts/conf.d/10-powerline-symbols.conf
 sudo echo '. /usr/local/bin/powerline/powerline/bindings/bash/powerline.sh' >> ~/.bashrc

# 6. Installer Zsh
 sudo apt install zsh

# 7. Installer Oh My Zsh
 sh -c "$(wget -O- https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

# 8. Vérification
 zsh --version
 echo $SHELL

```
### Installation des plugins

```bash
# 1. Installer Powerlevel10k Theme
 git clone --depth=1 https://github.com/romkatv/powerlevel10k.git  ${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k
 nano ~/.zshrc
 ZSH_THEME="powerlevel10k/powerlevel10k"
 source ~/.zshrc
 # Pour lancer la configuration = p10k configure

# 2. Autres (modifier ~/.zshrc)
 plugins=(git colored-man-pages zsh-autosuggestions zsh-syntax-highlighting web-search)

```

