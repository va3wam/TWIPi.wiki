Once you have installed Visual Studio Code (VSC) using these <a href="https://github.com/va3wam/TWIPi/wiki/Installing-Visual-Source-Code-and-Plugins">instructions</a> you need to configure your environment. Here is what I did and I encourage you to do the same. Note these instructions were done on a macOS High Sierra system.

# Set up GIT
I used these <a href="https://www.theregister.co.uk/2015/12/07/visual_studio_code_git_integration/">instructions</a> to guide me through these steps.
* Create a directory on your hard drive where you wish to keep the local git repository. I used ``/Documents/VSC`` under my user directory.
*  In a terminal session (I used the terminal inside VSC) navigate to that newly created directory and type the command ``git clone https://github.com/va3wam/TWIPi.git``. Note that this repository will appear as a directory called "TWIPi".
* In the same terminal session type the command ``git config --global user.name x `` (where x is your github ID). This is what git uses to attach your identity to your submissions. 
* Click on the Source Control icon located along the left side of the VCS window. 
* Click on the little Initialize Repository icon at the top of the tool bar
* Navigate to the TWIPi directory you just pulled from GitHUB and click create repository

# Set up PlatformIO
NOTE: This plugin has specific ideas about how it wants directories structured so in order to make things look the way we want in GitHUB it is necessary to have our Arduino and Java directories contain the work TWIPi.


 