# How-to Set-up a Developer Environment on a Mac
_* How to install and use **brew**, the best tool for installing open source packages on the Mac._

_* A basic list of programs worth installing, particularly in data analytics environments._

_* How to install open source Python packages w/pip._

_* VS Code & IntelliJ!_

## Step-by-step guide
1. Install Xcode  from the Mac OS X App store. Make sure to open XCode and install the command line tools after XCode is installed.
1. Install latest version of Xquartz by downloading it from [here](https://www.xquartz.org/).
1. Follow instructions [here](https://docs.oracle.com/javase/8/docs/technotes/guides/install/mac_jdk.html) to install Java 8.
1. Use the standard way to install brew
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
5. Make sure brew is up-to-date and installed properly
```
brew update
brew update # yes, do it twice
brew doctor
```
6. Install brew casks and then do another brew update when done
```
brew tap caskroom/cask
brew tap caskroom/fonts
brew tap theseal/ssh-askpass
brew tap microsoft/mssql-preview https://github.com/Microsoft/homebrew-mssql-preview
```
7. Install some important/useful programs. Watch the logs as they provide important information for using these programs.
```
brew install wget       # some useful bash tools
brew install tmux
brew install python     # latest python 2.7 for aws
brew install python3    # latest python 3.x for azure and other stuff
brew install git        # latest version of git
brew install ssh-askpass # needed for rstudio - git integration
brew install scala
brew install sbt
brew install ammonite-repl  # ammonite repl basics. Ammonite is an extremely useful scala repl tool with many add on features.
brew install mongodb
brew install node       # optional - node is heavy duty and not used much in our stack
brew install gcc        # needed for R & python stuff
brew cask install mactex    # tex for mac
brew cask install font-fira-code # be sure to choose font firacode in IntelliJ and enable ligatures to get full value
brew install mssql-tools     # for silent install ACCEPT_EULA=y brew install mssql-tools
```
8. Update and upgrade brew often.
```
brew update
brew upgrade
brew cleanup # remove old versions
```
9. Useful brew commands
```
brew <cask> list <--version> # list installed brews. Must do separately for cask
brew cask outdated     # find outdate casks that might need reinstalling
brew cask reinstall <cask>
brew <cask> search
brew <cask> info # get info in repository
brew cask zap <cask> # totally uninstall the cask named <cask>
brew --help
```
10. Create a directory **Scripts** in your path and place these 2 scripts in it.

**pipupgrade.py**
```
import pip
from subprocess import call
 
for dist in pip.get_installed_distributions():
    call("pip2 install --upgrade " + dist.project_name, shell=True)

```
**pip3upgrade.py**
```
import pip
from subprocess import call
 
for dist in pip.get_installed_distributions():
    call("pip3 install --upgrade " + dist.project_name, shell=True)
```
11. Update pip and then run the above scripts after installing brew and then every time you update brew. Be sure to use pip2 and pip3 not pip whenever installing python libraries.
```
pip2 install --upgrade pip
python2 Scripts/pipupgrade.py
pip3 install --upgrade pip
python3 Scripts/pip3upgrade.py
```
12. Use  pip3 to install important and useful python packages:
```
pip3 install awscli     # AS now fully supports Python 3 for Lambda. Brew version uses Python 2
pip3 install boto3      # AWS python sdk
pip3 install paramiko   # python ssh
pip3 install PyYAML     # YAML parsing for python
pip3 install s3transfer # AWS s3 tools
pip3 install azure      # Azure python SDK
pip3 install azure-cli  # Azure v2 cli - see below
pip3 install pymongo    # mongo python driver
pip3 install paramiko   # python ssh
pip3 install PyYAML     # YAML parsing for python
pip3 install bottle     # python lightweight web framework
```
13. Brew and pip will be used often to install many open source packages and libraries so review their documentation to be familiar with additional features and capabilities.
14. Since we install Azure CLI tools with pip instead of curl, we need to edit some of the downloaded files as follows:
```
# File /usr/local/bin/az change last line to use python3 instead of python
python3 -m azure.cli "$@"
```
15. The above edit needs to be done each time pip updates the Azure CLI tools. If you run into problems after an update and the tools don't run properly, try the following:
```
pip3 install --upgrade --no-deps --force-reinstall azure-cli
pip3 install azure-cli
# then do above edit on the file and run
source /usr/local/bin/az.completion.sh
```
16. The following is a sample .bashrc file that supports these and other commands:
```
# awscli completion
complete -C aws_completer aws
# to fix LC_ALL issues in remote shells
export LC_ALL=en_US.UTF-8
export LANG=en_US.UTF-8
# define JAVA_HOME using Oracle supplied command
export JAVA_HOME=$(/System/Library/Frameworks/JavaVM.framework/Versions/Current/Commands/java_home)
# For a ipython notebook and pyspark integration
if which pyspark > /dev/null; then
  export SPARK_HOME="/usr/local/Cellar/apache-spark/2.1.0/libexec/"   # set to whatever version spark you have. Update when necessary
  export PYSPARK_SUBMIT_ARGS="--master local[2]"
fi
# ssh keys - add whatever additional keys
eval $(ssh-agent)
ssh-add -A >/dev/null 2>&1
ssh-add -K /Users/<username>/.ssh/id_rsa >/dev/null 2>&1
# azure cli 2.x
export PATH=/Users/<username>/Library/Python/3.6/bin:/usr/local/sbin:$PATH
source /usr/local/bin/az.completion.sh
# sync history
export HISTSIZE=10000
export HISTFILESIZE=10000
shopt -s histappend
export PROMPT_COMMAND="history -a; ${PROMPT_COMMAND}"
```
17. Some preparations for using git with various programs
```
ssh-keygen.exe -b 2048  # generate an ssh-key if you don't have any
git config --global user.email "<user>@<company.tld>"
git config --global user.name "<github-username>"
sudo ln -s /usr/local/bin/ssh-askpass /usr/X11R6/bin/ssh-askpass #needed for rstudio
ssh -vT git@github.com # so that you can ssh to github properly. Say "yes" to add github to known hosts
git config -l # check git configuration is set up properly with email and username
```
18. Download and install [IntelliJ Ultimate](https://www.jetbrains.com/idea/download/#section=mac). Follow the instructions for setup as listed in the Windows version (there might be very slight variations). To set up for Github follow instructions [here]().
19. Download and install the latest version of [Visual Studio Code](https://code.visualstudio.com/Download). Add the *Azure Extension Pack,CodeRunner, JSON Tools, Debugger for Chrome, Git Extension Pack, PowerShell, Python, IoT Extension Pack* extensions.
20. Lightbend is deprecating it's Activator tool which in the past could be used to download project templates. Instead they are supporting the sbt new feature for generating projects [from templates](http://www.scala-sbt.org/0.13/docs/sbt-new-and-Templates.html). You can learn more about Lightbend project templates at their [Getting Started hub](http://developer.lightbend.com/start/).