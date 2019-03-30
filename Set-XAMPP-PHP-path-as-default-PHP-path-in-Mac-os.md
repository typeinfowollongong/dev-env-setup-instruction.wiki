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

# How to add PHP server when creating new Eclipse workspace
1. Go to Eclipse->Preferences
2. On Preferenes window, unclasp PHP->Installed PHPs
3. Select Installed PHPs, click add button on the right 
4. On Edit PHP Executable window, enter name of PHP such as PHP7.2, 
5. Enter XAMPP php executable path: /Applications/XAMPP/xamppfiles/bin/php-7.2.10
6. Enter XAMPP php ini path: /Applications/XAMPP/xamppfiles/etc/php.ini
7. Click OK to save and quit. 
