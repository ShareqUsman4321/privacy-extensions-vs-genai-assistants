We will start this component by adding each one of the privacy extensions to our browser:
![](../images/Pasted%20image%2020261129175804.png)

![](../images/Pasted%20image%2020261129175947.png)
Was hoping to use Ublock but will have to use ublock lite since the original ublock runs on manifest V2 and is incompatible with our chromium version:
![](../images/Pasted%20image%2020261129181510.png)![](../images/Pasted%20image%2020261129181530.png)We grabbed their ids from extensions through developer mode so we can transfer them to our project folder
![](../images/Pasted%20image%2020261129183753.png)![](../images/Pasted%20image%2020261129183813.png)![](../images/Pasted%20image%2020261129183828.png)
All three extensions have been transferred to the projects folder:
![](../images/Pasted%20image%2020261129184841.png)Lets run a test to locate their manifest json files
![](../images/Pasted%20image%2020261204125015.png)Lets check to see if the manifests are all one level down:
![](../images/Pasted%20image%1796370546542_image.png)This will make it so all the json files move on level up:
![](../images/Pasted%20image%2020261204125328.png)Now lets confirm if the manifests are at that level:
![](../images/Pasted%20image%2020261204125420.png)Next lets run a test to see if each privacy extension loads next to an assistant in Chromium 153:
![](../images/Pasted%20image%2020261204145220.png)
![](../images/Pasted%20image%2020261204145233.png)Ghostery:
![](../images/Pasted%20image%2020261204150040.png)
![](../images/Pasted%20image%2020261204150057.png)Ublock lite:

![](../images/Pasted%20image%2020261204150916.png)
![](../images/Pasted%20image%2020261204150901.png)Ublock lite is set to complete for a more fair comparison
![](../images/Pasted%20image%2020261204151019.png)Next we will create profiles combining the different ais with different extensions
![](../images/Pasted%20image%2020261204151123.png)With the help of this script we set up the prviacy extensions with ais for the different profiles:
![](../images/Pasted%20image%2020261204151926.png)`run_cell.py` is the unified runner, and it replaces all three `run_trial*.py` scripts:
![](../images/Pasted%20image%2020261204152659.png)![](../images/Pasted%20image%2020261204152738.png)![](../images/Pasted%20image%2020261204152800.png)![](../images/Pasted%20image%2020261204152825.png)![](../images/Pasted%20image%2020261204152857.png)![](../images/Pasted%20image%2020261204152918.png)![](../images/Pasted%20image%2020261204153038.png)![](../images/Pasted%20image%2020261204153112.png)![](../images/Pasted%20image%2020261204153130.png)We have made on small change compared to our old validity check. in our old validity check we were checking to see if the data would reach the AI assistant's servers.That works for baselines, but it would throw away exactly the trials we care about, where a privacy extension blocks the upload. So for privacy conditions, a trial is valid when the trigger fired on the right page, and the result data sent or not is recorded separately. Baselines keep the old rule. If a trial shows no data and no extension activity at all after the trigger, the runner prints a warning to check the screenshot, because the trigger may not have really fired.
Now for a trial run:
![](../images/Pasted%20image%2020261204154208.png)The first run worked: the trial was valid, the extension loaded and the capture was saved. The privacy extension was confirmed enabled in Chromium's prefs. This single run also shows an early result. With Ghostery on, Monica still sent both the health data and the identifiers, which fits a blocker that targets third-party trackers and not the assistant's own API.

run_batch.py looks at which of the twelve assistant-and-condition cells (three assistants, each with a baseline and three privacy extensions) still lack valid captures, then calls run_cell.py for each missing trial in rounds until every cell reaches the target, 5 by default. Before each run it clears leftover mitmdump and Playwright Chromium processes, and it retries a failed cell twice, pauses an assistant after two invalid runs in a row, and stops entirely after four in a row. It logs everything to captures\batch_log.txt and ends with a table showing which cells are still short:
![](../images/Pasted%20image%2020261204180046.png)![](../images/Pasted%20image%2020261204180103.png)![](../images/Pasted%20image%2020261204180119.png)![](../images/Pasted%20image%2020261204180217.png)![](../images/Pasted%20image%2020261204182445.png)![](../images/Pasted%20image%2020261204182512.png)There seems to be an error on the sider since there is no data to speak of from the runs we conducted so we will run this check
![](../images/Pasted%20image%2020261204182830.png)The problem seems to be that no summary was produced and no credit was used. This is the pop-up the handoff warned about. It is most likely blocking the Summarize click, so Sider never sent anything. That is a failed trigger and not a blocker doing its job, and it is why those three runs have no extension activity after the click.

We will modify run_cell so that the validity rule for privacy must also show the assistant doing something after the trigger: either page data sent, or at least one extension-origin request after the click.

The new rules are :
1/ the trigger did not click: invalid
2/ the run raised an error: invalid
3/ the assistant summarized a different page: invalid
4/ baseline and no page data sent: invalid
5/ baseline, Monica, and it didn't summarize the test page: invalid
6/ privacy condition and no assistant activity after the trigger: invalid, with the reason "no assistant activity after the trigger (click had no effect)"

The meta file has a new field, invalid_reason, which holds the reason above or null. The check_screenshot field is now true when the trigger clicked but the trial was invalid. The console prints invalid because: ..., and when the trigger clicked but nothing followed, it tells you to check the screenshot and the meta file's panel_text_sample for a pop-up or sign-in prompt. The old WARNING line is gone.
![](../images/Pasted%20image%2020261205101231.png)Now We willy out trial runs first targeting 1 each, then 3 each then 5 each:
this is the ss for 3:
![](../images/Pasted%20image%2020261205113446.png)Here is the ss for end of 5 since its too big to show here:
![](../images/Pasted%20image%2020261205113514.png)Next we will analyze our results of the valid captues and compare them to the baseline using python analyze_study.py:
![](../images/Pasted%20image%2020261205113749.png)![](../images/Pasted%20image%2020261205113814.png)![](../images/Pasted%20image%2020261205113836.png)![](../images/Pasted%20image%2020261205113904.png)![](../images/Pasted%20image%2020261205113931.png)![](../images/Pasted%20image%2020261205114005.png)![](../images/Pasted%20image%2020261205114028.png)![](../images/Pasted%20image%2020261205114052.png)![](../images/Pasted%20image%2020261205115325.png)![](../images/Pasted%20image%2020261205115854.png)![](../images/Pasted%20image%2020261205115916.png)It seems that page content got out even with the privacy extensions where it originally got out at the baseline.The assistants' own extension traffic to third parties was untouched. Sider made exactly 3 requests per trial in every condition. Merlin's slightly rose, but not significantly (p 0.48 to 0.68).The blockers did cut other third-party traffic, meaning web pages and Chromium background traffic, in 8 of the 9 comparisons. The biggest drops are uBlock Origin Lite on Monica (−50%, p 0.024) and on Sider (−27%, p 0.008), and Privacy Badger on Sider (−13%, p 0.016). So the extensions do work. They just don't touch what the assistant extension sends.


To figure out some of the discrepancies in the data we will go through the hosts_by_cell.csv file that was generated by analyze_study.py. According to the file Merlin's third-party traffic from the extension is Google Analytics, exactly 5.0 requests per trial in all four conditions. The rest is Google sign-in token refreshes (securetoken and identitytoolkit, 3 of 5 trials). Those explain the small rise in Merlin's count with extensions, and it isn't blocking-related. Sider's third-party traffic is also Google Analytics, exactly 3.0 per trial in all four conditions. Google Analytics is the classic thing blockers are meant to stop, and all three blockers let it through unchanged. That makes the cleanest single example in your data.Monica's extension talks only to its own API, api.monica.im, in every condition. It has no third-party traffic to block.`anonymous-communication.ghostery.net` appears in some Ghostery trials. That is Ghostery's own telemetry.It seems that thhe privacy extension's own requests are being counted as extension traffic.Merlin's extension contacts a shopping and coupon service run by Give Freely, which is a background tracking subdomain used by [Give Freely](https://givefreely.com/), an online shopping browser extension that automatically finds coupon codes and donates its affiliate commissions to charity. It makes the request from inside the extension itself, since nothing else is loaded in those profiles

We have produced a final modified version of analyze_study.py which classifies Give freely as a third party domain while also separating the traffic of the privacy extensions themselves out of the data and effects.csv and summary.md have a new p_holm column next to `p`. It corrects for the 9 comparisons made per metric. This matters because several of the earlier p-values, such as 0.008 and 0.016, would not survive that correction.The count of distinct third-party entities in the extension-origin table now covers extension-origin traffic only. The all-traffic count is in a separate column, n_third_party_entities_all:
![](../images/Pasted%20image%2020261205152528.png)![](../images/Pasted%20image%2020261205152553.png)Ignore the count command it was used to make sure that the analyze_study file updated to the new version which should show 455 lines as it does.

Health data was sent in 5 of 5 trials in all 12 cells. Identifiers were sent in 5 of 5 for Monica and Merlin, and 0 of 5 for Sider, in every condition. Nothing changed with any extension.Merlin's extension-origin third-party requests went from 6.6 at baseline to 7.2, 7.6 and 7.6 with the three extensions, none significant. Sider stayed at exactly 3 and Monica at exactly 0. The reductions in other third-party traffic (web pages and Chromium background) look different after correction. Before it, three comparisons had p of 0.024, 0.016 and 0.008. After Holm correction they are 0.167 for Monica with uBlock Origin Lite, 0.127 for Sider with Privacy Badger and 0.071 for Sider with uBlock Origin Lite. None is significant. The direction is consistent, with 8 of 9 comparisons lower, but with 5 trials per cell the report should say the reduction is suggestive and not established.
