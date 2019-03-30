# How to Install Command Line Tools on the Mac
1. Open the “Terminal” application, found in /Applications/Utilities/
2. Enter the following command into a single line of the terminal: 
`xcode-select --install`
3. A software update popup window will appear that asks: “The xcode-select command requires the command line developer tools. Would you like to install the tools now?” Click “**Install**”, then agree to the Terms of Service when requested
4. What Installs with Command Line Tools and Where
`/Library/Developer/CommandLineTools/`

# How to Install Homebrew on Mac OS
1. Open the “Terminal” application, found in /Applications/Utilities/
2. Enter the following command into a single line of the terminal: 
`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
3. Enter the administrator password (required by sudo execution) to begin installation
4. After finished off the installation, press for help information `brew help`

# How to Install and uninstall Nodejs and npm through Home-brew on Mac OS
1. Open the “Terminal” application
2. Enter command into terminal by `brew install node`
3. After installation, enter command to check Node and npm 
`node -v`
`npm -v`
4. uninstall node and npm by entering `brew uninstall node`

# How to set XAMPP PHP as default php
1. Start up Terminal.
2. Type "cd ~/" to go to your home folder.
3. sudo nano ~/.bash_profile to add or edit bash_profile
4. Add following scripts: 
`export XAMPP_HOME=/Applications/XAMPP`
`export PATH=${XAMPP_HOME}/bin:${PATH}`
`export PATH`
5. press Ctr+O to save and Ctr+X to quit.
6. enter which PHP, it will show the 
'/Applications/XAMPP/bin/php'
