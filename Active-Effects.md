Settings for Custom Active Effect configurations.

![Active Effect Settings](https://user-images.githubusercontent.com/7693704/181379423-ed9bf3cf-c9f8-405d-b767-f93a1ed4cc2a.png)

## Stack Configurations

When enabled configurations mapped to Active Effects will stack on top instead of overriding each other if they have differing fields. Any matching field will still be overwritten by the higher priority or more recently applied Active Effect.

## Global Effect Configuration

Any [[configuration|Active-Effect-Configurations]] mapped to an active effect here will be applied to ALL tokens. Mapping defined under the same name for a specific token/actor will override the global ones.

## Disable ALL Token Effect Icons

Prevents any Active Effect from being drawn on the token.

Setting disabled:

![effectEnabled](https://user-images.githubusercontent.com/7693704/181381393-0c5f56c3-8a69-45c6-a79c-2bf49c1238b8.gif)


Setting enabled:

![disabledEffect](https://user-images.githubusercontent.com/7693704/181381203-a5ead2df-91e8-4f15-b104-6966842348a2.gif)


## Disable SOME Token Effect Icons

Prevent any effect from [Effects with custom configurations](#effects-with-custom-configurations) and [Additional Resticted Effects](#additional-restricted-effects) settings from being drawn on the token.

## Effects with custom configurations

Effects will not be drawn if a custom mapping exists either globally or for the token.

In the example bellow 'Asleep' and 'Stunned' Active Effects have custom mappings:

![someEffect](https://user-images.githubusercontent.com/7693704/181381816-e4c1f0ee-d8bc-4a4f-ac09-f9bb3ced94af.gif)

## Additional Restricted Effects

A comma seperated list of Active Effect names that should not be drawn on the token.