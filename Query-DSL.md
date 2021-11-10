Keybite HTTP requests are JSON objects consisting of multiple queries. You can also execute queries one at a time by running the Keybite CLI.

A query is a string consisting of a DSL (domain-specific language) keyword, an index name, and optionally an identifier and/or some data. For example, inserting a record into an auto index uses the `insert` keyword, the name of the index to insert into, and the data to insert. An example insert query: `insert users { "email": "admin@example.com", "created": "2021-11-09 11:01:00" }`

Note that keywords are specific to the index type you're using. Currently, Keybite does not validate the index type against the query keyword being used, so it's important to get this right. The two index types are [auto indexes](Auto Indexes) and [map indexes](Map Indexes). The commands are the same except that map indexes' commands are suffixed with `_key`, as these indexes use user-specified keys. Additionally, map indexes support upsert operations via `upsert_key`, where auto indexes logically do not support this operation.

## Reference of Keybite Keywords and Syntax

* **query**
  * Retrieves an item from an auto index.
  * Syntax: `query [auto index name] [numeric key]`
  * Returns: the value of the requested key
* **query_key**
  * Retrieves an item from a map index.
  * Syntax: `query_key [map index name] [string key]`
  * Returns: the value of the requested key
* **insert**
  * Inserts an item into an auto index.
  * Syntax: `insert [auto index name] data...`
  * All text after the index name is considered data to insert
  * Returns: the key of the inserted item.
* **insert_key**
  * Inserts an item into a map index.
  * Syntax: `insert_key [map index name] [string key] data...`
  * All text after the string key is considered data to insert
  * Returns: the key of the inserted item.
* **update**
  * Updates an existing item in an auto index.
  * Syntax: `update [auto index name] [numeric key] data...`
  * All text after the numeric key is considered to be the new value of the key
  * Returns: the updated key
* **update_key**
  * Updates an existing item in a map index.
  * Syntax: `update_key [map index name] [string key] data...`
  * All text after the string key is considered to be the new value of the key
  * Returns: the updated key
* **upsert_key**
  * Inserts an item into a map index, or if the key already exists, updates its value.
  * Syntax: `upsert_key [map index name] [string key] data...`
  * All text after the string key is considered data to insert or update
  * Returns: the updated key
* **delete**
  * Deletes an item from an auto index.
  * Syntax: `delete [auto index name] [numeric key]
  * Returns: the deleted key
* **delete_key**
  * Deletes an item from a map index.
  * Syntax: `delete_key [map index name] [string key]
  * Returns: the deleted key
* **list**
  * Lists items (both key and value) in an auto index.
  * Syntax: `list [auto index name] [limit?] [offset?] ["asc"|"desc"?]
  * limit, offset, and direction are optional
  * direction must be one of "asc" or "desc"
  * limit must be specified to use offset
  * direction may be used with limit, limit and offset, or neither
  * Returns: an object mapping keys to values
* **list_key**
  * Lists items (both key and value) in a map index.
  * Syntax: `list_key [map index name] [limit?] [offset?] ["asc"|"desc"?]
  * limit, offset, and direction are optional
  * direction must be one of "asc" or "desc"
  * limit must be specified to use offset
  * direction may be used with limit, limit and offset, or neither
  * Returns: an object mapping keys to values
* **count**
  * Counts items in an auto index.
  * Syntax: `count [auto index name]`
  * Returns: an integer count of items in the index
* **count_key**
  * Counts items in a map index.
  * Syntax: `count_key [map index name]`
  * Returns: an integer count of items in the index
* **create_auto_index**
  * Creates a new auto index.
  * Syntax: `create_auto_index [name]`
  * Returns: the created index name
* **create_map_index**
  * Creates a new map index.
  * Syntax: `create_map_index [name]`
  * Returns: the created index name
* **drop_auto_index**
  * Drops an existing auto index.
  * Syntax: `drop_auto_index [auto index name]`
  * Returns: the dropped index name
* **drop_map_index**
  * Drops an existing map index.
  * Syntax: `drop_map_index [map index name]`
  * Returns: the dropped index name

