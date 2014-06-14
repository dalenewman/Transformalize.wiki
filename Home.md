Transformalize was originally designed to "de-normalize" and transform relation databases to star model databases.  What does it mean to go from a normalized database to a star model?  Oh I was hoping you wouldn't ask that...

###Relational, Normalized Model###
Basically, you'll find that relational databases are often made up of many tables.  There are so many tables because the designer is trying to keep all the different types of information separate.  He doesn't want the same data duplicated across tables, because it creates the possibility for inconsistency.  He could reduce the number of tables by adding more columns, but he would limit himself by the number of columns added.  So, you guessed it, he makes more tables instead.  More or less, this process of finding the right place to put the right data is normalization, and usually it translates into "the more normalized it is, the more tables you have."

With a normalized database, the tables are related to each other by keys (a unique identifier for a record in the table).  One table joins to another, that table joins to another, and so on and so forth.

###Star Model###
To create a star model, you pick out one important part of the data.  Pick a key fact that you're interested in.  It should have some numbers in it. For example, in an e-commerce database, it might be an order detail record with quantities and prices.  Then, you pull the important fact, and the keys that relate to the fact into a single table, so that there is no more than one relationship between the fact, and any other related table.  This de-normalizes the data, but that's okay because you're not using it for OLTP (online transaction processing) anymore.  Instead, you're just reading the data.  You get a read performance boost, plus, with the help of a single view that joins the star together, your queries won't need any joins at all.

* [[connections|Configuration Connections]]