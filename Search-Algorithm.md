Allows to change the search algorithm used by the module. By default the module will only return images that fully contain the Token/Actor name (exact search), but you can also enable approximate searches (fuzzy search) and configure the acceptable percentage match.

!["Search Algorithm Settings"](https://github.com/Aedif/TokenVariants/blob/master/docs/algorithms.png?raw=true)

## Exact

*Exact* search algorithm will require every alphanumeric character in the search to exist in the path or file name. Special characters such as ``\@{}[]£"$`` will be removed before the comparison being made.

For example a search using ``Dragon (Puff)`` will be simplified to ``dragonpuff`` and then compared to simplified file names:

- ``Dragon Puff.jpg`` -> ``dragonpuff``
- ``Dragon_puff.webm`` -> ``dragonpuff``
- ``DragonPuff_2.png`` -> ``dragonpuff2``

All of the above would match the search since they all contain ``dragonpuff``. Some examples of file names that would not match:

- ``Dragon Spuff`` -> ``dragonspuff``
- ``Puff Dragon`` -> ``puffdragon``

The above while in some ways similar will not be matched as they do not contain an exact match to ``dragonpuff``

## Fuzzy ([Fuse.js](https://fusejs.io/))

*Fuzzy* search algorithm will perform approximate searches. Unlike *exact* algorithm slight mismatches between the search term and the file names will be tolerated according to the the tolerance defined in the **Percentage match** setting.