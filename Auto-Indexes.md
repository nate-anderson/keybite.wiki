An auto index (or auto-incrementing key index) is a collection of data for which there is no natural, cardinal identifier. For example, users on a web app. If a user signs up, you are likely to collect several pieces of information that should be tied together. For this, you need a guaranteed unique way to reference that user across your system. Inserting their data into an auto index will assign it to a unique identifier and then provide that identifier to you. Here's an example.

Say a new user signs up for your app. Since the most unique user-provided information is usually the user's email address, we will consider that their defining characteristic. So we can insert their email address into an index called `user` and get back and integer that can be used to identify them throughout the system:

`insert user address@example.com`

If you execute this query, you'll get back the unique identifier. If this is the first data inserted into the `user` index, the resulting identifier will be `1`. Each inserted user will increment the unique identifier by one, so the next user's ID will be `2` and so on.

To get this information back from the index, you need to query the index for the unique ID provided at the time of insertion.

`query user 1`

In this case will give you `address@example.com` 

You can also update data once inserted, with the `update` command:

`update user 1 address2@example.com` will update the existing data, such that

`query user 1` returns the new address, address2@example.com.