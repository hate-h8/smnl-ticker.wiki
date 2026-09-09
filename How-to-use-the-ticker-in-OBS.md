The steps below assume you're already familiar with OBS.

1. Open OBS
2. Add a new [browser source](https://obsproject.com/kb/browser-source)
3. Under Properties for the browser source, set the following values:
	- URL: https://hate-h8.github.io/smnl-ticker/smnl_ticker_sheets.html
	- Width: 1920
	- Height: 1080
		* width & height should be the same as your output resolution which you can find in: Settings -> Video
	- FPS: 60
	- Custom CSS: leave blank
4. Click on the browser source. Right click, go to Interact. This should open a full screen version of the ticker
5. On your keyboard click 'Shift + E' to open up the settings. Paste the json into the textbox under 'Transfer'. Click Load settings above. Click done.
	- We will get the json in a future step
6. Resize the game capture to fit the space available. Right click your game capture, go to Transform > Edit Transform. Set the following values:
	- This is different from user to user, but you really only want to be tinkering with 'Size' for it to fit your display.

Currently you cannot edit the ticker inside of OBS, you need to do it in the browser.

1. Open https://hate-h8.github.io/smnl-ticker/smnl_ticker_sheets.htmls in a browser
2. On your keyboard click 'Shift + E' to open up the settings. Read the instructions and edit away. 
3. Once you are done click 'Copy current settings', copy the text that now appears in the box below 'Transfer'
	- This creates a json that you need to copy to OBS
4. Go back to OBS, interact with the browser source (step 4 from above), open the settings (step 5 from above), and paste the settings into the box below 'Transfer'
5. Click 'Load settings above' then click 'Done'
