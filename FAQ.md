# FAQ

### Why is my wallet Balance not showing in ForkFarmer?

If you installed a new fork and you never issued a "<forkname> wallet show" you probably have not skipped the Backup message. Open up a console (Windows:Rightclick on the fork => Explore => CMD or Powershell; Linux:Rightclick on the Fork => Explore => Open Terminal) and type "<forkname> wallet show". Skip the message using the "s" button. From now on your balance should show. This message only occures once after a fresh install.



### I see many columns in Screenshots of other Users that I dont have. How can I make them visible?

Rightclick on one of the column headers. Now you get a whole list of all possible columns that can be shown by ForkFarmer.




### What does #W; FN; WN; ETW; Equity in the Column Headers even mean?

* #W = Number of Wallets that are detected for each fork
* ETW = Estimated Time of Winning; The time you SHOULD win a block. Does not guarantee that you will win within this timeframe.
* Equity = The Sum of your Balance multiplied by the current Price of the Fork
* FN = Full Node
* WN = Wallet Node

Some farmers dont want or need to run a Full Node of a fork. This Checkbox also determines how this forks will be started if you start them using  Forkfarmer.

* FN & WN = start farmer
* FN = start harvester, start wallet
* WN = start farmer-no-wallet
* Neither = start harvester

You can also edit this in ForkFarmer if you for example wish to add the "-r" option. Rightclick any fork => Action => Edit Start
