# Welcome to the wiki!

Here is a basic tutorial on how to use the code.

### 1. Install the Dependencies
In this case, the dependencies are the `requests` and `bs4` modules. If struggling to find installation info for the latter, look it up by its full name: "BeautifulSoup". Also, if you're having trouble installing the dependencies, I highly recommend the software Anaconda -- it provides an easy means of managing Python environments and there are numerous tutorials on how to link it to Visual Studios Code which is a commonly used IDE (and the IDE I used to test the code in this repo). If you go the Anaconda route, all necessary modules should be pre-installed, further simplifying the process.

### 2. Get the Necessary Inputs for the Code
To do so, we'll need two things: (1) A valid URL for an Ebay search and (2) The number of hits for said search.

To start, first go to Ebay.com and search up an item that you want info on.

![](https://github.com/lub34/Ebay-Webscraper-for-Getting-Average-Product-Price/blob/main/Media/EbayWebsite.JPG)

![](https://github.com/lub34/Ebay-Webscraper-for-Getting-Average-Product-Price/blob/main/Media/EbayGenericSearch.JPG)

If you wish to toggle with the specifications on the left-side of the screen, the only tab I was able to toggle and still successfully run the code with acceptable accuracy was setting the 'Condition' tab to 'New'. My hope is to revisit the code around Christmas 2021 and hopefully make the code more robust to handle more specifications (until then, my apologies).

![](https://github.com/lub34/Ebay-Webscraper-for-Getting-Average-Product-Price/blob/main/Media/ConditionNew.JPG)

From there, add "**&_pgn=<x>**" where <x> is the page number of the search whose data you want to scrape. Typically, you'll only set this to page 1, as the most relevant info tends to be here. If you wish to go through multiple pages of data, you could add a 'for' loop that edits the url to increment the page number from 1 to whatever page you want to end at.

![](https://github.com/lub34/Ebay-Webscraper-for-Getting-Average-Product-Price/blob/main/Media/AddPageNumb.JPG)

Once you've added the page number to the url, copy paste it into the single quotes ' ' in line 66 of the code.

![](https://github.com/lub34/Ebay-Webscraper-for-Getting-Average-Product-Price/blob/main/Media/CopyPasteURL.JPG)

At this point, we've successfully added the first input to the code. To add the second, take the number of hits from the search page (boxed in red below)...

![](https://github.com/lub34/Ebay-Webscraper-for-Getting-Average-Product-Price/blob/main/Media/FindNumberOfHits.JPG)

...and set the variable 'numberOfHits' on line 67 of the code equal to it.

![](https://github.com/lub34/Ebay-Webscraper-for-Getting-Average-Product-Price/blob/main/Media/EnterNumberOfHits.JPG)

If you ever forget where the two user inputs are in the code, you can find there locations by looking for the only two comments (not named "TODO") that are in all caps.

From there, you can run the code and you should get a list contianing title, price, currency, and units sold info for each valid item in the search, along with the average price of the valid hits. The screenshot below illustrates this:

![](https://github.com/lub34/Ebay-Webscraper-for-Getting-Average-Product-Price/blob/main/Media/Results.JPG)

