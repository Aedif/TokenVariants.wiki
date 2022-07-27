World settings for the new Token HUD button:

![image](https://user-images.githubusercontent.com/7693704/181305840-5f43ac9d-5a93-4bd0-9ad1-7f12e0b0d7f3.png)


![image](https://user-images.githubusercontent.com/7693704/181305589-8da0796b-76a5-44f5-a177-8eacb9c85e13.png)

Also have a look at [[Token HUD Client Settings]] for visually configuring the HUD on the client side.

## Display only shared images

Only shared (images with a green arrow) will be displayed on the Token HUD.

## Include keywords in the search

By default only the full name search will be shown in the Token HUD. Enabling this will also include keyword searches. Look at [Search by Keyword](https://github.com/Aedif/TokenVariants/wiki/Search-Algorithm#search-by-keyword) for more details about keyword search.

## Include wildcard images

If the prototype token has been setup wild a wildcard path \[**1**\] (e.g. ``images/adventurers/*.png``), enabling of this setting will make the module perform a wildcard search and include all files in the Token HUD that match that wildcard:

![Prototype Token Configuration](https://user-images.githubusercontent.com/7693704/181307621-76d9e820-d81f-452c-b1e5-bdb05c361d77.png)


Note: 'Randomize Wildcard Images' \[2\] does NOT need to be enabled for this feature to work.

## Show full path on hover

By default hovering on an image on the Token HUD will show it's file name:

![Hover Show Name](https://user-images.githubusercontent.com/7693704/181308285-c45c9208-61b1-43e8-be69-8a85e2a05c26.png)


After enabling this setting the full path will be shown instead:

![image](https://user-images.githubusercontent.com/7693704/181308521-f3e3d6f8-e858-47ef-89f4-bedd9a676016.png)

## Update Actor portrait

By default selecting the image on the Token HUD will only update the Token image. Enabling this setting will also apply the image to the Actor sheet.

## Use a similarly named file

Behaves the same as [Sync Portrait and Token based on image name similarity](https://github.com/Aedif/TokenVariants/wiki/Randomizer#sync-portrait-and-token-based-on-image-name-similarity) in the [[Randomizer]] settings. Once the an image is selected on the Token HUD a separate search will be performed using the image name to find a matching Actor image.

