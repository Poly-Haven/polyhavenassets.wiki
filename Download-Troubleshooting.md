Are you having issues downloading our assets with [our Blender add-on](https://blendermarket.com/products/poly-haven-asset-browser)? This guide is for you!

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

This error is specific to some Mac users. A cause and solution for this issue is still being investigated, but it seems to be resolved by deleting all downloaded files as well as any assets you dragged into Blender, and re-downloading the asset library.

If working on the same scene file where you experienced errors before, you may need to change the asset browser's mode from the default `Append (Reuse Data)` to simply `Append` to avoid reusing any image datablocks that may still be present.

# Other issues

If you're experiencing any other problems while using the add-on, please [create a new issue here](https://github.com/Poly-Haven/polyhavenassets/issues). Be sure to include the full error message and explain what you did to get there.

