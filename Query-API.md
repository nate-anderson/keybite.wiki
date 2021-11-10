Keybite uses a unique query language for storing and accessing data. So far, you've seen single queries used as examples. If you have Keybite on your computer, you can run queries by entering them as arguments to the executable. On Unix-like systems, this will look like:

`./keybite query user 1`

`./keybite update user_email 1 admin2@example.com`

This is fine for learning and for manually updating data, but Keybite is meant to be used programmatically. When running as a web service, you can use Keybite by sending HTTP requests to it. Keybite's HTTP implementations allow sending multiple queries at once in the form of a JSON object. This lets you use Keybite like a simple database by grouping inserts and reads together and getting back populated JSON objects to work with in your program.

A Keybite HTTP query should be a JSON object with string keys mapped to queries. Keybite will return an object identical in form to the query object, but with query results instead of queries. For example, lets say we have the following indexes:

`fruit`

`vegetable`

`meat`

`cheese`

If we want to insert data into all of these indexes, our query would look like this:

```json
{
	"fruitId": "insert fruit apple",
	"vegetableId": "insert vegetable carrot",
	"meatId": "insert meat duck",
	"cheeseId": "insert cheese emmentaler"
}
```

We get back an object shaped the same, but with the results of our queries instead of the query strings themselves as the object values:

```json
{
	"fruitId": "2",
	"vegetableId": "1",
	"meatId": "5",
	"cheeseId": "405"
}
```

## Query Variables

The most powerful part of Keybite's query DSL is query variables. These allow you to use query results before they are retrieved. If you want to create a new user and associate their name and birthday with their newly generated user ID, your query object could look like this:

```json
{
	"userId": "insert user admin@example.com",
	"userName": "insert_key user_name :userId Admin User"
}
```

Notice that results of other queries can be referenced by prefixing them with a colon. Variables can only be used in the same query object, after which you have to retrieve your data fresh.