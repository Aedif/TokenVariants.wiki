!["Filter Settings"](https://github.com/Aedif/TokenVariants/blob/master/docs/filter_settings.png?raw=true)

_Example image setup for files labelled as so: Dragon_PRT.png, Dragon_TKN.png_

There are 3 types of searches; Portrait, Token, and General (Token+Portrait). Each of these searches can be configured with filters to specify text that must or must not be present in the file name or path.

In the example above a Portrait search results would include:

- Dragon_PRT.png
- RavenPRT.jpg
- William[PRT].webm

and exclude the following:

- Dragon_TKN.png
- RavenTKN.jpg
- William[TKN].webm

The opposite would be true for the Token search, and the General search would include both as the regular expression ``.*(TKN|PRT).*`` would match both kinds of file names.