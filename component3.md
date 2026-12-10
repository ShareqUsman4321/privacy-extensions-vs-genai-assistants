Continuing from where we left off earlier we will now perform test run using the word example to see if the script can accurately detect if specific content is present in the content or not.
![](images/Pasted%20image%2020261017215505.png)
From this run we can see that it did
Now that we have confirmed that this initial skeleton version of the pipeline works we will perform a live test  on the two html pages we had claude create earlier which we will start out by  creating a folder called test pages and pasting the HTML files into it

![](images/Pasted%20image%2020261018110732.png)Next we will copy one of the assistant AI's into the project folder (in this case I have choosen monica. We will do this by first going by first going to chrome and opening the extensions. There we will turn on developer mode
![](images/Pasted%20image%2020261018114022.png)Afterwards as we can see from the screen shot IDs have appeared underneath the extensions. The reason we are doing this is because normally when you install an extension chrome unpacks it into a hidden window in our user profile and in order for us to use chromium to test these extensions chromium needs to be able to load them which we can do by pointing chromium to the extension files with --load-extension however we will take this one step further by copying the extension files into our project folder in order to prevent chrome from auto updating extension in the future which would create a new folder and break our current pipeline  as well keeping the project self contained. We will find the files by posting the extension id into the following directory:
First of all we need to find out which user profile the extension is stored under since we cannot use default as I installed these extensions under an alternate account  which we will do with the following command:
Get-ChildItem "C:\Users\Dell\AppData\Local\Google\Chrome\User Data" -Directory | ForEach-Object { "$($_.Name): " + ((Get-ChildItem "$($_.FullName)\Extensions" -Directory -ErrorAction SilentlyContinue).Name -join ", ") }
This command will print out one line per profile with the extension ID inside then we simply have to match the extension ID with the one for Monica which I found earlier and came out to be ofpnmcalabcbjgholdjcjblkibolbppb.
![700](images/Pasted%20image%2020261018121545.png)

If you click onto this screen shot you will see that the 7th Id listed under profile 5 matches our profile ID for monica so we will be using profile 5 for this task
We will use the following directory to locate the extension files:
C:\Users\Dell\AppData\Local\Google\Chrome\User Data\profile 5\Extensions\ofpnmcalabcbjgholdjcjblkibolbppb

Now at this directory we find two folders:
![](images/Pasted%20image%2020261018121830.png)For our purposes we will use the newer 9.0.23_0 one 

We will move all these files into our project folder under a new folder called extensions and rename the folder to monica
![](images/Pasted%20image%2020261018123226.png)
Next we will make a python script to open a clean Chromium with only Monica installed, sends all its traffic through your mitmdump capture, open the test page, and wait while the sign in happens and click Monica. 
![](images/Pasted%20image%2020261018125255.png)We import path to handle file paths and then load playwright as we have done previous scripts before. Next we use ROOT = Path(__file__).parent to set the root to the folder launch.py is in and EXT = ROOT/"extensions"/"monica" to point to the folder where the copied monica extension files are stored. PROFILE = ROOT/"profiles"/"monica" sets the folder where the test browser keeps its own data like logins and settings, which keeps it separate from my normal chrome, and the folder is created automatically on the first run. URL = "http://localhost:8000/page1.html" is the test page that the local python server is hosting. Then with sync_playwright() as p: starts playwright and closes it properly when the block ends, and ctx = p.chromium.launch_persistent_context(str(PROFILE), ...) launches chromium using that profile folder, which is required because extensions will not load in the default temporary mode. headless=False makes the browser window visible since extensions generally do not work in headless mode and we need to see the window to sign in and click monica. The args line has two flags, --load-extension={EXT} loads monica from our copied folder and --disable-extensions-except={EXT} blocks every other extension so monica is the only one running. proxy={"server": "http://127.0.0.1:8080"} sends all of the browser's traffic
