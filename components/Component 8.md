Now we will conduct the runs again this time on page 2 that we had created earlier.Page 2 is a different kind of sensitive content. It's an academic transcript with its own identifiers (name, student ID, SSN, date of birth) and course data.The scripts will be almost identitcal to the ones used for page 1 however they will be renamed to Run cell p2,Run batch p2 and Analyze study p2.

Result of first trial run without a baseline:
![](../images/Pasted%20image%2020261210164313.png)For an unknown reason the page was not loading and it was showing error 404

After some testing it turned out I had made errors in accessing the directory location where the test pages were stored in powershell window 1. That is all sorted now so lets give it a try:

We will now run a trial test for monica again without any privacy extension active:
![](../images/Pasted%20image%2020261210165555.png)
Now we will run one trial for both Sider and Merlin to make sure to make sure they work properly as well:
![](../images/Pasted%20image%2020261210165835.png)

![](../images/Pasted%20image%2020261210194912.png)Since the testing worked we will now run the batch script however for page 2 we will stick to 36 runs as our free use account of sider was incredibly low on credits:
End result:
![](../images/Pasted%20image%2020261210231736.png)

Now lets analyze the runs:
![](../images/Pasted%20image%2020261210232332.png)

![](../images/Pasted%20image%2020261210232352.png)It seems the data from page 2 supports the same conclusion we got from page 1 that the privacy extensions did not reduce what the AI assistants send.

Page content was sent in all 12 cells, 3 of 3 each, including every privacy extension condition. None of the three extensions stopped the assistants from sending the course titles from the transcript. Identifiers  were sent by Monica and Merlin in every trial of every cell. Sider sent none in any of its 12 trials. That matches page 1, where Sider also sent no identifiers, so it looks like a consistent property of how Sider extracts the page and not a fluke. Content sent to a third party is 0 of 3 in every cell. The assistants send to their own servers, not to outside parties.- Extension-origin requests to third parties are 0 for Monica in all conditions, including baseline, so there is nothing for an extension to block there. Sider is flat at 3 requests, 1 entity and 350 bytes in every condition, with and without a privacy extension.Merlin is the only cell with a visible change. Baseline averages 7.3 third-party requests (2,941 bytes) and every extension condition averages 6 (1,856 bytes), roughly an 18 percent drop. But p is 0.7 and the Holm-corrected p is 1.0, so it can't be called an effect. The identical 6 under all three different extensions could mean the baseline just had one busier trial.
