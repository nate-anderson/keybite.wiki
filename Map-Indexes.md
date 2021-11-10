A map index stores data exactly where you tell it to. You provide the key and value both, and Keybite allows you to retrieve the value using the key you provided.

To insert data into a map index, the syntax looks like

`insert_key [map_index_name] [key] [data...]`

For example, to insert into a map index mapping fruits to colors, you would use something like

`insert_key fruit_color banana yellow`

Then, to retrieve the color of `banana`, you would use

`query_key fruit_color banana`

and get `yellow` as the result

Data in a map index can be updated with `update_key` the same way `update` can be used to update data in an auto index. Say the banana is a bit older:

`update_key fruit_color banana yellow and brown`

Map index keys can be any kind of string (up to the maximum length* and not containing spaces). Note that you can use integers, like those produced by auto indexes, as keys as well. This can be useful for storing simple data in a relational manner.

Say `insert user admin@example.com` returns the user ID `1`

You can associate new data with this user through their unique identifier by mapping to it in map indexes.

`insert_key user_name 1 Administrator`

`insert_key user_register 2020-07-01`

## Notes about Map Indexes

Under the hood, map indexes and auto indexes work very similarly, in that they store strings at numerical "addresses". Keybite hashes string keys to unique integers before storing data. This means that map index commands will not necessarily fail on auto indexes and vice versa, but the behavior is not defined. It's important to use the right commands with the right index types.

Uniquely hashing strings introduces limitations. A unique numeric hash of a string usually has more digits than the word does characters. This means the length of hashable strings is limited by the maximum number processable by the computer, which in Keybite's case is the maximum 64-bit unsigned integer of (2^64)-1, and thus, the longest string you can safely hash uniquely is limited.