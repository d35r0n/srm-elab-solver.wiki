# SRM Elab Solver
It is a simple Python program that I have made that will solve your e-lab automatically and the best thing about it is that it's free. You don't even have to see any of those shitty Ads that you have to see to find one question in some apps. So, before anything, I think you would like to see this program working right? Follow this link to see the program run: https://drive.google.com/open?id=14wXlX1pTFA3e39yjn2LI06KoK7ZPv-ED
# Using Elab Solver
Now that you've seen it work, you might be wondering how can you get it and use it on your account. Well, that's really simple!
## Requirements (Important):
* Windows OS (Preferred 10 but will work on others too)
* Chrome Browser (v81 or newer and if newer, you'll need to update webdriver.exe, more info below)
* Python 3.7 or newer
* Libraries: PyAutoGui & Selenium (Installation Instruction included in this post)
* Somewhat fast internet connection (More info ahead)
* And obviously the files I provided
## Instructions to Set Up the program
1. Download my Repository as a Zip from this link: https://github.com/d35r0n/srm-elab-solver/archive/master.zip
and unzip it anywhere but all the files in this zip must be at one place or the program won't work.
2. After that, make sure python and pip are added in your path environment and to do that, just open the command prompt,
type `python --version` and press enter and you'll be shown the version of installed python and do the same for pip like this: `pip --version` and see if it is working.
3. If any or both of them aren't working then here are two links to help you out:
   * https://geek-university.com/python/add-python-to-the-windows-path/
   * https://appuals.com/fix-pip-is-not-recognized-as-an-internal-or-external-command/
4. Once both of them are working, double click the Install_Requirements.bat and it will install the two libraries I told about in the requirements.
5. At this point, if everything is working perfectly, then you are pretty much ready to run the program.
## Important Note before running the Program
* My program isn't invincible and neither is it the Best one ever made which is why there can be some problems you face while making it work. I would be helping you as much as I can and thus I need you to first read all these instructions and troubleshooting before you run it.
* Also, since my Program isn't actually connected to the SRM server, it isn't very fast so you will have to keep it running for about 10-20 or  20-30 minutes or maybe even more, depending on your Internet Speed, Your Device Specifications, and how the e-lab server is at the moment you run it.
* Also, while the program is running, you can't use your device and obviously your device shouldn't sleep, shutdown or hibernate because it will stop the program.
* And finally, I stated before too but read all the text below before you run it so that you don't run into problems.
## Instructions to Run the Program
1. Go to the folder where all the files are.
2. Open the file named "login_info.py" in any text editor and then change the Registration Number and Password to your Registration Number and Password and save the file.
3. Keep pressing the Shift button and right-click anywhere on the blank area and select "Open PowerShell window here" or "Open Command Prompt window here" option.
4. Then drag the newly opened window to the extreme left and let it snap to the left area of the screen.
5. Type `python elabSolver.py` and press Enter.
6. It will open a Chrome window and then you have to drag the chrome window to the extreme right of your screen just like you did with the Terminal Window.
7. Now Once you have repositioned the windows so that Terminal is taking left half of the screen and Chrome is taking right half of the screen, then come to the Terminal window (PowerShell or Command Prompt window) and press Enter where it says to do so.
8. The program will start running and solving your program and now you just have to sit back and relax while the program solves for you.
## Troubleshooting
0. Outdated chromedriver.exe or outdated Chrome Browser: If the terminal shows an error about the chromedriver being outdated or that it was made for some other version of chrome, follow this link: https://chromedriver.chromium.org/downloads to download the latest chromedriver and also, before downloading, check your chrome version by going to settings and clicking "about chrome" option. Then match with the version of chromedriver.exe and download it, replace it with the one in the folder before.
1. First off, It is almost impossible for the program to go in an infinite loop since It only uses for loops but if you want to close the program for any reason before it completes its execution, then just click on the Terminal Window and press CTRL+C or just close the Terminal Window.
2. Now since I told you my program isn't the best of all, from my inspection, my program can basically break due to two main reasons(if you set it up correctly):
   1. Different Resolution of Screens
   2. Relatively Slow Internet Connection
### Solving the Major 2 Problems
So, if you are having problems, maybe solving the problems above will fix the code for you. 
1. The solution for the Different Resolution is a bit difficult as compared to the Internet Speed connection problem:
   * Open Chrome, open e-lab, login to your account, select "DAA" and don't open any question
   * Click and drag the Chrome window to the extreme right to make it snap to occupy the right area of your screen
   * Open the Terminal window just like you did in instructions in the folder where all the files I gave are
   * Drag and snap the Terminal Window to the Left area just like you did to the Chrome but to the left
   * Type `python get_mouse_position.py` and press Enter, It will show you your current mouse position continuously 
   * Open notes app on your phone or bring some pen & paper to write the coordinates I tell you to
   * Bring your Mouse pointer to the 1st question of the 1st wheel and just leave the mouse, make sure the pointer is on the 1st question which means Q.1 and not Q.300 and then note the X and Y from the Terminal Window
   * After that, open any question and then in that, bring your mouse to the first line of the code and preferably on the first letter of the first line of code and then leave the mouse and note the coordinates
   * You can close both the Terminal and Chrome window now
   * Now open the elabSolver.py and edit the line `firstQLoc = ((GetSystemMetrics(0))-480),((GetSystemMetrics(1))-679)` to `firstQLoc = X,Y` and instead of X and Y here, add the X and Y coordinates you noted for the First Question in the Wheel.
   * Then, edit the line `codeLoc = ((GetSystemMetrics(0))-585),((GetSystemMetrics(1))-642)` to `codeLoc = X2, Y2` where you have to replace X2 with the X Coordinate of the First Line of the Code you noted earlier and Y2 is Y of the same. Then save the Program.
   * This will solve the resolution problem.
2. Now, the second problem is the Internet Connection Speed problem and this will majorly affect people with Relatively Slower Internet Connection. So, In order to solve it, here are the instructions:
   * Open the elabSolver.py and find the line `speedFactor = 10` and just lower it down and then the program will run slower than it normally does so it matches with the internet speed that you have. **Warning: This value must only be changed Fractionally, and not bu Natural numbers** meaning don't just go and change the number to 5 because then the program will become TOO slow and this goes the other way too, if you believe you have a high-speed internet connection and that the e-lab server isn't going to stop or slow down, then don't go ramping up the value to 100 or the program will just break. Use point values, decrease it by 0.1 or 0.2 etc. to slow it down and increase by 0.1 and 0.2 etc. to make it faster.
   * After changing the value, save the program.
## Final Notes:
Thanks a lot for taking a time to read this and all I want is to help the fellow SRMites and thus If you know someone who needs a program like this, please do share it to them. I am not money-minded which is why this program is totally free, open-source, it doesn't cost you a single penny and best thing is that it's secure since your password never leaves your device. Now since it is absolutely free, the only thing it costs is your time which I think we all have plenty of in these days lol. Well, that's all, enjoy the program, bye!