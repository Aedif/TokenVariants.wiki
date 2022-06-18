The directories that will be scanned for art can be set here. All of the sub-directories will be searched as well so feel free to organise your art as you wish.

![Search Paths Settings](https://github.com/Aedif/TokenVariants/blob/master/docs/search_paths.png?raw=true)

The root of these paths is assumed to be Foundry VTT's local Data folder. The same folder where you would find your worlds, systems, and modules.

By default 'Token Variants' will attempt to search [Caeora's Maps, Tokens, and Assets](https://foundryvtt.com/packages/caeora-maps-tokens-assets) asset folder if installed.

Clicking on the folder icon will open up a File browser which will let you to select the folder you want to be scanned. Entering 'rolltable' as a source and selecting the dice icon will open up a dialog instead with all of the available rollable tables.

![image](https://user-images.githubusercontent.com/7693704/174459994-593956ef-99ae-46dc-abf7-d238bb02d5d2.png)


Formats:

- [Configured](https://foundryvtt.com/article/aws-s3/) AWS S3 bucket: **s3:bucketName | path/in/the/bucket/**
- Rolltables: **rolltable | rolltable name**
- Imgur galleries: **imgur | galleryID**
  - e.g. https://imgur.com/gallery/ **JweWCpf** -> imgur | **JweWCpf**
  - Imgur paths can be automatically converted to RollTables by pressing the "**<<**" button
  - **!!!** Imgur galleries cannot be accessed when running Foundry on 'localhost'
- For your ForgeVTT asset library see **Forge Asset Library Paths** setting

By default the module will scan these sources only when the world is loaded or when the [Search Paths](https://github.com/Aedif/TokenVariants/wiki/Search-Paths) settings have changed. If new art is added while the world is still open it will not be found by the module. Disabling '**Cache**' will force the scan to be done every time an art search is performed at a potentially significant cost to speed at which the art is displayed to the user depending on the number of images.

For small directories and rolltables the performance hit is negligible so experiment with the convenience/performance trade-offs until you find the right balance.
