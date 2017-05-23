## Summary of the Problem

Media no longer plays back in the Google Chrome Browser.  In Avalon 5 and 6 an error message is displayed stating that Flash is not installed, even if it is.  In Avalon 4 the player loads but shows only zeroes for the duration. 

# Error in Avalon 5 and Avalon 6
![Avalon 5 and Avalon 6 error](http://imgur.com/HiUOYQr.png)

 
First noticed on 23 May 2017 with Google Chrome 58.0.3029.110, although this may apply to previous versions of Google Chrome.

## Resolution

1. Open Google Chrome and enter `chrome://settings/content` into the address bar.
1. Scroll to the *Flash* section of the window that appears.  ![Flash Section of Chrome](http://imgur.com/4BcxhWX.png)
1. Ensure that the radio button for _Block sites from running Flash_ is *not* selected.  By default the recommended _Ask first..._ radio button should be selected.
1. 