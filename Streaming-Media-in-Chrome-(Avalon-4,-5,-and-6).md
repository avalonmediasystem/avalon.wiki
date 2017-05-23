## Summary of the Problem

Media no longer plays back in the Google Chrome Browser.  In Avalon 5 and 6 an error message is displayed stating that Flash is required to play items, even if you have Flash installed.  In Avalon 4 the player loads but shows only zeroes for the duration. 

First noticed on 23 May 2017 with Google Chrome 58.0.3029.110, although this may apply to previous versions of Google Chrome.  Confirmed to apply to Avalon 4, 5, and 6.

#### Error in Avalon 5 and Avalon 6
![Avalon 5 and Avalon 6 error](http://imgur.com/XqMSt7H.png)

#### Error in Avalon 4
_Note that while the video post loads, the duration in the scrubber bar shows a length of 00:00._
![Avalon 4 Error](http://imgur.com/QFXDOuq.png)


## Resolution

1. Open Google Chrome and enter `chrome://settings/content` into the address bar.
1. Scroll to the *Flash* section of the window that appears.  ![Flash Section of Chrome](http://imgur.com/4BcxhWX.png)
1. Ensure that the radio button for _Block sites from running Flash_ is *not* selected.  By default the recommended _Ask first..._ radio button should be selected.
1. Click on the manage _Manage Exceptions_ button ![Flash Exceptions Pane](http://imgur.com/jaVaM3G.png)
  1.  Enter the base path of your Avalon server into the text box.  This is the web address you enter to get to Avalon's home page and is probably in the form of `something.yourinstitution.edu`.  
  1.  Click on the _Done_ button
1.  Reload the Chrome tab containing the Avalon media object you wish to stream, it should now play.