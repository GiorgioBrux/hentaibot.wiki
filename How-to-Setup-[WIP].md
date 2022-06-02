This will guide you through ~all~ most of the necessary steps to set-up hentaibot from scratch.<br>
I've tried to make this tutorial as noob-friendly as possible, feel free to skip steps if you already have the necessary stuff installed.
I'll write the second part of the guide as soon as possible.

## Installing Node.js
I reccomend using [Volta](https://docs.volta.sh/guide/getting-started) to manage your node.js installation on Windows/MacOs/Linux.
After following the installation instructions on the volta website, type `volta install latest` to download the latest version of nodejs needed for hentaibot.

## Installing Git
### Windows
For windows, either use a package manager...
```bash
#Install git using scoop
scoop install git
#Install git using chocolatey
choco install git
```
or install it the windows-way from [here](https://git-scm.com/download/win), making sure to pick the appropriate architecture (32bit or 64bit) for your system.
### Linux
On linux, use the package manager of your distro to install git.
Below you can find a non-exhaustive list of examples.
```bash
#Arch linux
sudo pacman -S git
#Debian-based
sudo apt install git
# RPM-based
sudo dnf install git
```
### MacOs
Check [here](https://git-scm.com/download/mac) for instructions on how to install git for MacOs.
## Cloning the repo
Open a cmd (on Windows) or a terminal/console (on Linux/MacOs). Move to your desired directory using cd (e.g. `C:\Users\<myuser>\Desktop` or `~` (linux/macOs shortcut for home)<br>
After you've done so, run `git clone https://github.com/GiorgioBrux/hentaibot.git`<br>
This will clone the hentaibot sourcecode to your computer. After you've done so, keep your terminal open.<br>
We'll need it to start the bot shortly.
## Creating the custom config file
To use the bot you need to specify at least a few options.<br>
The default config is at `/src/constants-default.js`. It's reccomended that you leave it alone, and instead create a `/src/constants-custom.js` file with your changes.<br>
This will allow you to update easily, with the downside that any changes to the default config will apply to your bot unless you specified them in the `constants-custom.js` file. <br><br>
If this downside is acceptable to you, follow the instructions [here](https://github.com/GiorgioBrux/hentaibot#installation).<br>
## Getting the MongoDB Url
Assuming you've got the custom config file, you'll notice that most fields are empty. This is because you need to fill them in!<br>
Starting from MongoDB, it's the database hentaibot uses for much of its functions (including searching duplicates).<br>
You can self-host your MongoDB cluster, or you can get it free or very cheapely from many providers on the internet.<br>
The follow instructions will guide you through a way to get a free instance from MongoDB cloud. If you want a database from someone else go for it, asssuming it's still MongoDB it will work fine.<br>


