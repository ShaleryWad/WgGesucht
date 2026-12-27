## WgGesucht
Script which updates the ads listed on WgGesucht

### Getting Started:
Currently only the Firefox webdriver is supported. In order to use other browsers too you have to download the specific drivers (e.g. Chrome: https://sites.google.com/chromium.org/driver/) and unpack them. Next you to add the path where the unpacked driver is stored to the environemnt variable setting (add path to PATH). In the script code you only have to replace the browser.Firefox() with e.g. browser.Chrome().

### Adjusting Login-Info:
Create a file named `.env` in the same folder as `ads_updater.py` and add your WG-Gesucht login, without quotes:

```
WG_USERNAME=your-email@example.com
WG_PASSWORD=your-password
```

The `.env` file is ignored by Git. Never commit it or share it.

At last you only have to update the ads-array in `ads_updater.py` with the specific ad_ids (Lookup in Page-URL)

### To-Do's:
-  Testing
-  Support for other browsers
-  Setting up a "how to" to turn it into a batch file and add it to the task scheduler
