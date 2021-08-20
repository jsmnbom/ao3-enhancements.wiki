Pre-releases are found on the github releases page: https://github.com/jsmnbom/ao3-enhancements/releases

I am still figuring out how Firefox and Chrome handle excising user data, for now please make sure to have backups ready in case something happens.

## Firefox

Consider only installing pre-releases in a [separate profile](https://support.mozilla.org/en-US/kb/dedicated-profiles-firefox-installation) (or a [separate edition](https://www.reddit.com/r/firefox/wiki/switching-to-firefox/release-channels)) from the one you normally use, since pre-releases could mess with your data. Now might also be a good time to take a backup of your data by doing to the AO3 Enhancements options page and finding the export button under Advanced.

Simply find the `ao3-enhancements-VERSION.firefox.xpi` file under assets under the release page, and click it. Firefox should prompt you if you want to install the extension.

_Note that this extension will NOT auto update and it's not recommended that you run pre-releases for an extended period of time._

## Chrome

Installation on chrome is a little harder than on Firefox, but it is still fairly simple. The first thing you want to make sure is like with Firefox, that you are either using a different profile than your normal one, or that you have taken a backup of your AO3 Enhancements data.

Then you want to download the `ao3-enhancements-VERSION.chrome.zip` file under assets on the release page. Then extract that zip file into a folder.

Then open chrome and go to `chrome://extensions`, here you will first enable `Developer Mode` in the top right corner. A new "Load unpacked extension" button should have appeared. Click it, and choose the folder you just extracted the files to earlier (it should directly contain a `manifest.json` file).

_Note that this extension will NOT auto update and it's not recommended that you run pre-releases for an extended period of time._

## Android (Firefox)

Haven't figured out an easy way of doing this yet, without requiring web-ext. Do let me know if you know of any ^^