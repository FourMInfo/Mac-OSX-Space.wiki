# How to Set Up a Dev Environment on a Mac
_How to install and use **brew**, the best tool for installing open source packages on the Mac._
- _A basic list of programs worth installing, particularly in data analytics environments._
- _How to install open source Python packages w/Anaconda._
- _VS Code & IntelliJ!_

## Step-by-step guide
1. Install `Xcode`  from the Mac OS X App store. Make sure to open `XCode` and install the command line tools after `XCode` is installed.
2. Install latest version of `Xquartz` by downloading it from [here][1].
3. Use the standard way to [install brew][3]
	```
	/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)
	```
4. Make sure `brew` is up-to-date and installed properly
	```
	brew update
	brew doctor
	```
5. Install `brew casks` and then do another `brew` update when done
	```
	brew tap homebrew/homebrew-cask
	brew tap homebrew/cask-fonts
	brew tap homebrew/cask-versions
	brew tap theseal/ssh-askpass
	brew tap cloudfoundry/tap
	brew tap microsoft/mssql-release
	brew tap azure/draft
	brew tap azure/functions
	brew tap AdoptOpenJDK/openjdk
	```
6. The next step is to set up `zsh`. There are many levels of customization possible. You can read a detailed example [here][29]. We will provide a simpler approach. First, you need to install the Fira Code font and `zsh` itself, using brew:
	```
	brew cask install font-fira-code # be sure to later choose the Fira Code font in IntelliJ and VS Code and enable ligatures to get full value
	# This is optional since zsh is now default. Use brew if you don't trust Apple will update
	#brew install zsh
	```
	If you  do want to use the brew version of zsh then follow the instructions [here][30]. Then install `Oh My Zsh` a community-driven framework for managing your zsh configuration:
	```
	sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"
	```
	There are multiple modifications to the standard OMZ and `zsh` configuration file. You can see a pretty simple one in the `.zshrc` file, found in the files section of this repository. This replaces `.bashrc`. In addition, the specific configurations not related to the shell itself but related to specific installed software are found in the `.zshenv` file, a sample of which--related to the installations below--is also provided.

6. Currently, you need Java 8 to compile Scala code (see [this article][2] on Scala-Java Compatibility). Given Oracle's change in Java licensing terms you should use OpenJdk for new versions. This makes installing Java a bit more complicated than in the past:
	```
	brew cask install adoptopenjdk8-openj9
	brew cask install adoptopenjdk14-openj9
	brew cask install adoptopenjdk14-openj9
	brew install jenv
	```

	Add these commands to your `.bashrc` and then run them in your terminal:
	```
	export PATH="$HOME/.jenv/bin:$PATH"
	eval "$(jenv init -)"
	```
	Add Java 8 to your environments:
	```
	jenv add /Library/Java/JavaVirtualMachines/adoptopenjdk-8-openj9.jdk/Contents/Home/
	```
	Check you have all the Java versions you want:
	```
	jenv versions
	```
	Read [this][18] article to learn more about `jenv` and how to use it properly.
7. Install some important/useful programs. Watch the logs as they provide important information for using these programs.
	```
	# some useful bash tools
	brew install wget       
	brew install wput
	brew install curl
	brew install bash  # install the latest version of bash so you can use bash completion
	# Next two are optional
	#brew install bash-completion
	#brew cask install osxfuse
	brew install sshfs
	brew install coreutils
	brew install deadline
	brew install cfssl
	brew install tmux
	brew install git        # latest version of git
	brew install ssh-askpass # needed for rstudio - git integration
	# scala related
	brew install sbt
	brew install coursier/formulas/coursier
	brew install ammonite-repl  # ammonite repl basics. Ammonite is an extremely useful scala repl tool with many add on features.
	brew install mill
	# programming related
	brew install postgresql
	brew install node       # optional. Node is heavy duty so only install if your really need it (consider ScalaJS and e.g. http4s instead)
	brew install dotnet
	brew install mono
	brew install msodbcsql17 mssql-tools
	brew cask install powershell
	brew install golang
	brew install hugo
	brew install rustup
	# kubernetes related
	brew install kubernetes-cli
	brew install kubernetes-helm
	brew install draft
	brew install cf-cli # IBM Bluemix Cloud Foundry
	brew install openshift-cli
	# Hashicorp stack
	brew install terraform
	brew install vault
	brew install azure-cli
	brew install mosh
	```
8. Update and upgrade `brew` often.
	```
	brew update
	brew upgrade
	brew cleanup # remove old versions
	```
9. Useful `brew` commands
	```
	brew <cask> list <--version> # list installed brews. Must do separately for cask
	brew cask outdated     # find outdate casks that might need reinstalling
	brew cask reinstall <cask>
	brew <cask> search
	brew <cask> info # get info in repository
	brew cask zap <cask> # totally uninstall the cask named <cask>
	brew update-reset # when update isn’t working 
	brew --help
	```
10. Python and R are such fusterclucks that installing them using `brew` and without environments is extremely problematic. The best tool to use is `Anaconda`. Execute the following steps to set Conda up:
	```
	mkdir /usr/local/Applications
	wget https://repo.continuum.io/miniconda/Miniconda3-latest-MacOSX-x86_64.sh
	chmod +x Miniconda3-latest-MacOSX-x86_64.sh
	./Miniconda3-latest-MacOSX-x86_64.sh
	# you will be prompted for which directory to put miniconda. Use /usr/local/Applications/miniconda3
	```
11. Once the installation is complete, add the following lines to your `.bashrc` OR `.zshrc` and re-login:
	```
	# conda
	. /usr/local/Applications/minconda3/etc/profile.d/conda.sh
	conda activate   # later you can use this to activate your most often used environment when you start
	```
12. Create a Conda environment for AWS cli:
	```
	conda create --name aws -c anaconda python=3.6
	conda activate aws
	conda install -c conda-forge awscli ansible boto3 fs.sshfs
	```
13. Create a Conda environment for R and RStudio and Jupyter:
	```
    conda create --name jupyterr -c anaconda python=3.6
	conda activate jupyterr
	conda install -c anaconda jupyter
	conda install -c conda-forge jupyter_nbextensions_configurator jupyter_contrib_nbextensions fs.sshfs
	conda install -c r r r-irkernel
	conda install -c r rstudio
	brew install apache-spark
	SCALA_VERSION=2.12.8 ALMOND_VERSION=0.3.1
	coursier bootstrap -r jitpack -i user -I user:sh.almond:scala-kernel-api_$SCALA_VERSION:$ALMOND_VERSION \
	sh.almond:scala-kernel_$SCALA_VERSION:$ALMOND_VERSION -o almond
	almond —-install
	rm -rf almond
	conda install -c conda-forge jupyterlab
	conda install -c conda-forge spylon-kernel
	python -m spylon_kernel install
	```
14. [Here][6] is a sample `.bashrc` file that supports these and other commands
15. Set up Git and Github following the instructions [here][7].
16. Download and install [IntelliJ][8]. Follow the instructions for setup as listed in the Windows version (there might be very slight variations). To set up for Github follow instructions [here]().
17. Download and install the latest version of [Visual Studio Code][10].  Set it up following the instructions [here][11].
18. `Stack` is Haskell’s closest equivalent to `sbt`. Along with the VS Code Intero plugin, it is the easiest way to work with the Haskell ecosystem. You can set up a Haskell project so you can edit in VS Code using `stack`  as in the instructions below. You can also use it to run the REPL, and subsequently build and run programs, just like with Scala's `sbt`:
	```
	# First you need to install it - brew is not reliable here
	curl -sSL https://get.haskellstack.org/ | sh
	# Install useful tools in the Stack directory
	stack build intero weeder hlint --copy-compiler-tool
	# Create a project
	stack new <Haskell Project Name>
	cd <Haskell Project Name>
	stack setup
	stack ghci    # run the GHC REPL 
	```
19. Install [Docker for Mac][26]

## Related Links

Link | Description
---|---
[Brew][14] | Homepage for Brew Project 
[Cask][15] | Brew Cask Doco
[Ammonite][17] | Ammonite Doco
[Jenv][18] | How to use `jenv`
[Boto 3][19] | AWS Boto 3 Python SDK Quickstart Doco
[Azure CLI 2][20] | Azure CLI 2 Guide
[Azure Python][21] | Azure Python SDK Installation and Resources Doco
[Bash History][22] | How to Use Bash History Guide
[Preserve History][23] | Preserve Bash History in Multiple Terminal Windows StackExchange
[Haskell Stack][25] | Haskell Stack Doco
[Setting up Haskell][28] | An Opinionated Guide to Haskell in 2018
[Stack templates][27] | Using Stack Templates to Create a New Project

[1]:	https://www.xquartz.org/
[2]:	https://docs.scala-lang.org/overviews/jdk-compatibility/overview.html
[3]:	https://brew.sh/
[4]:	https://github.com/FourMInfo/MacOSXWiki/blob/master/pipupgrade.py
[5]:	https://github.com/FourMInfo/MacOSXWiki/blob/master/pip3upgrade.py
[6]:	https://github.com/FourMInfo/MacOSXWiki/blob/master/.bashrc
[7]:	https://github.com/FourMInfo/DevOps-Space/wiki/Git-and-Github
[8]:	https://www.jetbrains.com/idea/download/#section=mac
[10]:	https://code.visualstudio.com/Download
[11]:	https://github.com/FourMInfo/DevOps-Space/wiki/VSCode
[12]:	http://www.scala-sbt.org/0.13/docs/sbt-new-and-Templates.html
[13]:	http://developer.lightbend.com/start/
[14]:	https://brew.sh/
[15]:	https://caskroom.github.io
[16]:	https://pip.pypa.io/en/stable/
[17]:	http://www.lihaoyi.com/Ammonite/
[18]:	https://developer.bring.com/blog/configuring-jenv-the-right-way/
[19]:	http://boto3.readthedocs.io/en/latest/guide/quickstart.html
[20]:	https://docs.microsoft.com/en-us/cli/azure/overview
[21]:	https://docs.microsoft.com/en-us/azure/python-how-to-install
[22]:	https://www.digitalocean.com/community/tutorials/how-to-use-bash-history-commands-and-expansions-on-a-linux-vps
[23]:	https://unix.stackexchange.com/questions/1288/preserve-bash-history-in-multiple-terminal-windows
[24]:	http://developer.lightbend.com/
[25]:	https://docs.haskellstack.org/en/v1.0.2/GUIDE/
[26]:	https://docs.docker.com/docker-for-mac/install/
[27]:	https://github.com/commercialhaskell/stack-templates
[28]:	https://lexi-lambda.github.io/blog/2018/02/10/an-opinionated-guide-to-haskell-in-2018/#any-flavor-you-like
[29]:   https://sourabhbajaj.com/mac-setup/iTerm/zsh.html
[30]:   https://rick.cogley.info/post/use-homebrew-zsh-instead-of-the-osx-default/