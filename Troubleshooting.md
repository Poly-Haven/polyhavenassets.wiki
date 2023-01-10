Are you having issues downloading or using our assets with [our Blender add-on](https://blendermarket.com/products/poly-haven-asset-browser)? This guide is for you!

# There are no categories in the sidebar!

This sometimes happens the first time you install the add-on and download the assets. Simply restarting Blender will make the categories/catalogs show up.

# Thumbnails are always loading slowly

Usually thumbnails will take a few seconds to load the first time you see them, and from then on appear practically instantly.

If your thumbnails are always loading slowly, even after restarting Blender, please add your feedback here: https://github.com/Poly-Haven/polyhavenassets/issues/35.

# Connection errors

Our image CDN seems to be blocked in China and Turkey for some users, which may result in connection errors being shown when trying to fetch assets.

We've set up an alternative domain to try and get around this. To use it, simply check "Use alternative CDN" in the add-on's preferences (v1.0.2+ required):

![2022-08-29_09-43-17_blender](https://user-images.githubusercontent.com/5604661/187150332-f9ca0279-1923-41a5-8d79-454d159e6807.png)

This setting will only help if your errors are related to the `cdn.polyhaven.com` domain. If instead you're having connection issues to `dl.polyhaven.org` or other URLs, I'm afraid your only option is to try and use a VPN to work around the issue.

If you absolutely can't resolve the problem, feel free to get in touch with the Blender Market support for a refund.

# SSL errors

For some reason, a small set of users may experience SSL errors when downloading assets. We're not really sure why this happens as we're not in control of our own SSL certificates (instead they're managed by our various storage hosts).

While generally not recommended, you can try to disable SSL verification completely in the preferences:

![2022-08-29_09-43-27_blender](https://user-images.githubusercontent.com/5604661/187151233-c6b57eeb-d3e7-4b61-99ec-e065b14eed32.png)

# ValueError: '/Volumes/...' is not in the subpath of '...' OR one path is relative and the other is absolute.

This issue has been fixed in `v1.0.3` - please check for updates in your user preferences!

# There is no "Fetch Assets" Button

First double check that this add-on is enabled, you've created a new asset library called exactly `Poly Haven`, and you've selected this library from the dropdown menu in the asset browser.

If there's still no *Fetch assets* button in the header, then this is likely **caused by another add-on overriding the UI** and removing our button.

Known add-ons that may cause issues with ours are:

* Asset Management:PyClone

If it's not that, then you'll have to try and find which one it is by slowly disabling other add-ons that you have enabled. Perhaps start with any add-ons that modify the Blender UI, such as panel organizers or other asset browser related tools.

**Once you do find the culprit, please let us know** by [creating an issue](https://github.com/Poly-Haven/polyhavenassets/issues/new) so that we can look into creating a workaround or resolving the incompatibility.

# Asset Browser is Empty

The first thing to check is that you are using a compatible Blender version. This add-on requires **Blender 3.2** or higher. Also make sure you are using the latest version of the add-on by checking for updates in the add-on preferences.

If you are using a compatible version, then check the [Info Editor](https://docs.blender.org/manual/en/latest/editors/info_editor.html) for error messages when clicking the *Fetch Assets* button, you may be having one of the issues above.

If you don't see any error messages in the Info Editor, try delete the contents of your asset library folder and re-fetch all the assets again.

Finally, the last place to check is the system console. On Windows this can be shown with the button in the [Window menu](https://i.stack.imgur.com/hK3bu.jpg). On Linux & Mac, you'll need to [launch Blender from a terminal](https://docs.blender.org/manual/en/latest/advanced/command_line/launch/index.html). Any uncaught errors will be shown there and may help you understand the issue. If not, feel free to [create a new issue here](https://github.com/Poly-Haven/polyhavenassets/issues/new?assignees=&labels=&template=bug_report.md&title=) so we can help figure it out.

# Assets appear pink or will not import

Pink textures in Blender indicate that it cannot load the file it is looking for. Occasionally this can be caused by moving your asset library around or accidentally deleting files.

Whatever the cause, you can fix this by Revalidating your files:

![2023-01-10_15-49-46](https://user-images.githubusercontent.com/5604661/211568732-73bac564-f243-468d-ab42-793677358fce.png)

This will force-check all assets are what they should be, having the correct metadata and file hashes.

# Other issues

If you're experiencing any other problems while using the add-on, please [create a new issue here](https://github.com/Poly-Haven/polyhavenassets/issues/new?assignees=&labels=&template=bug_report.md&title=). Be sure to include the full error message and explain what you did to get there.

