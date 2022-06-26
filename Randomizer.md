When enabled will automatically assign random images to Actor portraits and/or Tokens. Keep in mind that pop-ups will not appear regardless of how the [[Pop-up]] settings are configured if the image is being randomized.

![Randomizer Settings](https://github.com/Aedif/TokenVariants/blob/master/docs/randomizer_settings.png)

# Randomize

Ticking these checkboxes will enable randomization.

## Portrait image on Actor Create

Portrait/Actor sheet image will be randomized when the Actor is first created. **PORTRAIT** ([[Search Filters]]) type search will be performed and an image randomly selected from it.

## Token image on Token Create

Token image will be randomized when a token is dragged on the canvas or created through a macro or some other automated means. **TOKEN** ([[Search Filters]]) type search will be performed and an image randomly selected from it.

## Token image on Token copy+paste

Token Variant Art draws a distinction between tokens being created by copy pasting (Cmd+C -> Cmd+V) and all other means of creating a token. This setting will specifically randomize token images only when the token is being created via copy pasting. **TOKEN** ([[Search Filters]]) type search will be performed and an image randomly selected from it.

## Apply Token image to Portrait

[Portrait](#portrait-image-on-actor-create) randomization will cause both the Portrait and Token to have same images. However randomization specifically of the token will not update the portrait with the same image. This setting is a means to instruct the module to do so.

## Different images for Portrait and Token

TODO