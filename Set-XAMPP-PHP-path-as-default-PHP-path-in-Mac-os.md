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
