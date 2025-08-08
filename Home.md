# Welcome to the AHK-OneNote-Folder-Link-Workaround wiki!

## → OneNote FIXED!  This means this work-around is no longer needed. 

I am leaving this up here for the time being in case it is helpful in use cases other than OneNote.  

For a couple of months in the summer of 2025, OneNote was updated to **block links** to local folders on your own computer, even if they are "trusted" locations such as OneDrive folders.

This wiki (1) proposes a workaround using a custom protocol handler (Local Explorer) and (2) provides an AutoHotKey script for converting links to work with the custom protocol.

## The Local Explorer Helper

The Local Explorer browser extension to Chromium-based browsers requires a helper program (a .exe installer) enabling you create web-like URI strings like "localexplorer:C:\Windows" and the locally executing program will treat it like a web link and direct it to the Local Explorer custom protocol handler program which will open the folder.  It works for files as well.

## Here are the steps:

1. Download and install the helper program for Local Explorer.  The link to the helper program [[http://goo.gl/trX9bB](http://goo.gl/trX9bB)] is in the description for the Local Explorer browser extension.  I am copying it here.  It goes to a Google repository, so you might think it is sketchy.  If you're concerned, access the link from the [Google Chrome Web Store](https://chromewebstore.google.com/detail/local-explorer-open-file/eokekhgpaakbkfkmjjcbffibkencdfkl) instead.  

2. Prepend `localexplorer:` to your path in the link inside OneNote (or other programs).  OneNote will treat it like a web URL, and the Local Explorer helper will redirect the URL to the local file system.

## AutoHotKey Script for Easy Link Conversions

To make link conversions easy, I created the [AutoHotKey script](https://github.com/lenehey/AHK-OneNote-Folder-Link-Workaround/blob/main/OneNote%20Folder%20Link%20Workaround.AHK)  (for AHK v2) uploaded to **this repository**.

With AutoHotKey, you select a link to a folder, then press Alt+Shift+L and then paste the link into OneNote.  All it does is place "localexplorer:" in front of your link text.  It works for differently-formatted links, as well.  With this tool, every time you see a link that doesn't work, edit the link, select the link (it should be already selected when you open the edit dialog) then press Alt+shift+L then Alt+V.  Then the link is fixed and you can continue working as before.

