# Basic Usage

Here's a short video on how to install the add-on, which also covers initial setup and basic usage: https://youtu.be/ku_xv6WV6UE

[![2022-08-31_09-54-24_firefox](https://user-images.githubusercontent.com/5604661/187624199-8d5e8921-f7cb-4cbb-98a3-9f318558c6b1.jpg)](https://youtu.be/ku_xv6WV6UE)

## Initial setup:

0. Install the zip file.
1. After enabling the add-on, [add a new Asset Library](https://file.coffee/u/sPrJY2-9578l2WjmmOA3n.png) in your preferences called `Poly Haven`. This is where assets will be downloaded to.
2. Open the asset browser editor and select the Poly Haven library at the top left.
3. Click the ***Fetch Assets*** button in the header of the asset browser.
4. After the initial download (which currently is around 3.3GB), simply drag and drop the assets into your scene.

If you're having issues downloading assets, please check the [troubleshooting guide](https://github.com/Poly-Haven/polyhavenassets/wiki/Download-Troubleshooting).

## Changing asset resolutions

![2022-08-30_15-59-52_blender](https://user-images.githubusercontent.com/5604661/187624587-ea7ee0be-6805-46f4-ad8e-97a9c8e679e1.png)

By default, assets are imported at 1k resolution, however they're generally available at at least 8k or higher.

To change the resolution, simply use the dropdown menu in the asset panel.

* For **HDRIs**, this panel is located in the [world settings](https://user-images.githubusercontent.com/5604661/187624587-ea7ee0be-6805-46f4-ad8e-97a9c8e679e1.png).
* For textures, it's in the [material settings](https://user-images.githubusercontent.com/5604661/187625795-0f84123e-f10e-4f67-8d64-ba719d0f2579.png).
* For models, it's in the [object settings](https://user-images.githubusercontent.com/5604661/187626021-87009cf3-b80d-47f3-938d-dad725fe3ba5.png).
* For models where you've clicked *Make instances real*, you'll find it in the [material settings](https://user-images.githubusercontent.com/5604661/187626036-ef20cccd-1f19-465a-a912-a13ba7e0f3e4.png).

## HDRI Controls

HDRIs are imported with a simple node group that exposes two controls: Rotation and Strength.

![2022-08-31_10-07-54_blender](https://user-images.githubusercontent.com/5604661/187626833-b902cc77-e768-48c5-8027-70adfd8d14ca.png)

## Texture Controls

![2022-08-31_10-22-26_blender](https://user-images.githubusercontent.com/5604661/187631107-bbf84424-6311-4a12-8415-7b4a8d53ccd5.png)

### Automatic Scale

Our textures are made at a variety of scales depending on the surface we photoscanned to create them. Typically they are around 2 meters square, but can range anywhere from 10cm to 80m.

Manually eyeballing the scale according to the size of the objects you're applying it to is obviously an inconvenience and will certainly be inaccurate. For this reason, we record the actual real-world size of the textures, and provide a **Fix Texture Scale** button in the material panel to adjust the texture mapping scale to match.

This analyses the objects you have the material assigned to and calculates the average mesh surface area, and then sets the scale of the mapping nodes to the appropriate value to make the material match our measured real-world scale.

### Automatic Displacement

Almost all of our materials are designed to be used with real mesh displacement, using tessellation/adaptive subdivision.

There are a few settings to change in Blender and modifiers to set up in order to get this working correctly. Rather than doing that manually, there is a **Set up displacement** button in the material panel.

## Editing Models

Models are imported as collection instances. If you need to edit the model at all, simply select it and press `Ctrl-A` -> `Make Instances Real`.

You'll still be able to edit the object's texture resolution (now located in the Material settings instead of the Object settings), on a per-material basis.

# Have a question?

Feel free to shoot us a message on the Blender Market!