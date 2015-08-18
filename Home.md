### How to set up XcodePostFacto

Before building, be sure to change what you're building to "xpf-bootstrap". This can be done through choosing Product - Scheme - xpf-bootstrap. Then hit build.

![screen shot 2015-08-18 at 3 40 30 pm](https://cloud.githubusercontent.com/assets/6680542/9324733/7e978366-45bf-11e5-91fc-eb166f48fe65.png)

Find out where the built framework is at by expanding "Products" folder in the sidebar, then right clicking "xpf-bootstrap.framework" and choose Show in Finder. Go find Versions/A/xpf-bootstrap. Go to Terminal. Paste in "DYLD_INSERT_LIBRARIES=", then drag "xpf-bootstrap" into the terminal window. 

![screen shot 2015-08-18 at 3 42 37 pm](https://cloud.githubusercontent.com/assets/6680542/9324795/0cabdc2e-45c0-11e5-8377-10b1016e9367.png)

Then find the binary of your Xcode 6.3.x file by right clicking on Xcode app, choosing Show Package Contents.

![screen shot 2015-08-18 at 3 45 31 pm](https://cloud.githubusercontent.com/assets/6680542/9324848/869cc052-45c0-11e5-9a38-c2f9e24afd10.png)

Go to /Contents/MacOS/Xcode. Then drag that into the terminal window as well. Then hit enter.

![screen shot 2015-08-18 at 3 45 50 pm](https://cloud.githubusercontent.com/assets/6680542/9324849/88cd80d2-45c0-11e5-8c31-033629f8e078.png)

This should be clear enough...