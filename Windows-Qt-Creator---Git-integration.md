# Windows Qt Creator / Git integration

I had some trouble getting Qt talk to GitHub on Windows. As others seem to have also this is a quick note to help others and me to remember how to set up Qt Creator and Git to talk to GitHub.

The main problem people seem to have is getting Qt creator to push changes that have been made to the local repository back to GitHub. It seems that Git asks for user credentials and on Windows Qt wont prompt the user to fill in these values and hence times out after a minute (I have seen it working correctly on Linux though). To solve this I used `git config --global credential.helper wincred` to remember my credentials by putting them manually in one time in the command window.

### Programs I downloaded

Got open source 32bit MinGW Qt from http://www.qt.io/download/ 

Also got 64bit MinGW/Qt addon from http://sourceforge.net/projects/qt64ng/?source=navbar
 
Got http://msysgit.github.io/  (on installation chose the second option to add to the PATH)

### From the command line I typed...

`git clone https://github.com/jontio/JMSK`

`git config --global user.name jontio`

`git config --global user.email jontio@i4free.co.nz`

`git config --global credential.helper wincred`

: Made a change to a file and commit (I did this in Qt creator (tools -- git -- local repository -- commit), not sure how to do this on the command line)

`git push`

: Put in my username and password when prompted

Now git remembers my name and password and pushing from Qt wont timeout.
