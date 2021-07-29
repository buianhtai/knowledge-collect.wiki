Why sub-database and table (how to design the database level when designing a highly concurrent system)? Which sub-database and sub-table middleware have been used? What are the advantages and disadvantages of different database and table middleware? How do you specifically split the database vertically or horizontally?

Interviewer psychoanalysis
In fact, this piece must be related to high concurrency , because the sub-database and sub-table must be to support the two problems of high concurrency and large data volume . And to be honest now, especially for Internet company interviews, they will basically come to this kind of interview. It is really impossible not to ask such a common technical problem of sub-database and sub-table, and if you don't know it, it is really unreasonable!

Analysis of Interview Questions
Why sub-database and sub-table? (When designing a high-concurrency system, how to design the database level?)
To put it bluntly, sub-library and sub-table are two different things. Don't confuse it. It may be that the optical sub-library does not separate the table, or the optical sub-library does not separate the table. It is possible.

Let me first throw out a scene for everyone.

Suppose we are now a small startup company (or a new department that has just emerged from a BAT company), now there are 200,000 registered users, 10,000 active users per day, 1,000 data per day, and every second during peak periods The maximum number of concurrent requests is 10. My goodness, just this kind of system, just find someone with several years of work experience, and then bring a few who have just been trained, you can do whatever you want.

It turned out that we were so lucky. A CEO took us down the road. The business developed rapidly. After a few months, the number of registered users reached 20 million! 1 million daily active users! There are 100,000 pieces of data in a single table every day! The maximum number of requests per second in the peak period reaches 1000! At the same time, the company also went through two rounds of financing and received several hundred million yuan! The company's valuation has reached an astonishing hundreds of millions of dollars! This is the rhythm of the little unicorn!

Okay, it's okay, now everyone feels that the pressure is a little bit heavy, why? Because there are more than 100,000 pieces of data every day, there are more than 3 million pieces of data in a month, and now we have several million data in a single table, and it will soon break through 10 million. But I can barely hold it. The peak period request is now 1000, we have deployed several machines online, load balance is done, and the database can support 1000QPS. But everyone is starting to feel a little worried now, what do you do next...

In the next few months, my goodness, the CEO is so awesome, the number of company users has reached 100 million, and the company continues to raise billions of yuan! The company's valuation has reached a staggering billions of dollars, and it has become the most powerful star startup company in China this year! God, we are so lucky.

But we are also unfortunate at the same time, because at this time there are tens of millions of active users every day, and as many as 500,000 new data in a single table every day, the total data volume of a table has reached 20 to 30 million! Can't hold it! The database disk capacity is constantly being consumed! The peak concurrency is amazing 5000~8000! Stop kidding, brother. I assure you that your system is not supported now, it is already down!

Okay, so you can almost understand how the sub-database and sub-tables are going here. In fact, this follows the development of your company's business. The better your company's business development, the more users and the greater the amount of data. Larger, the greater the amount of requests, then you must not be able to support a single database.

Sub-table
For example, if you have tens of millions of data in a single table, are you sure you can hold it? Absolutely not. The amount of data in a single table is too large , which will greatly affect the performance of your sql execution. After that, your sql may run very slowly. Generally speaking, based on my experience, when the single meter reaches a few million, the performance will be relatively poor, and you will score the meter.

What does sub-table mean? It is to put the data of one table in multiple tables, and then when you query, you will check one table. For example, divide tables according to user id, and put a user's data in one table. Then you can operate that table for one user during operation. In this way, the data volume of each table can be controlled within a controllable range, for example, each table is fixed within 2 million.

Sub-library
What does sub-library mean? It is your library. Generally speaking, it can support up to 2000 concurrency at most. It must be expanded. And a healthy single library concurrency value should be kept at about 1000 per second, not too big. Then you can split the data of one library into multiple libraries, and access one library when you access it.

This is the so-called sub-database and sub-table . Why sub-database and sub-table? Do you get it.

#	Before sub-library and sub-table	After sub-database and sub-table
Concurrency support	MySQL stand-alone deployment cannot handle high concurrency	MySQL from a single machine to multiple machines, the concurrency that can withstand increases many times
Disk usage	MySQL stand-alone disk capacity is almost full	Split into multiple libraries, greatly reducing database server disk usage
SQL execution performance	The amount of data in a single table is too large, and the more SQL runs, the slower it gets	The amount of data in a single table is reduced, and the efficiency of SQL execution is significantly improved
Which sub-database and sub-table middleware have been used? What are the advantages and disadvantages of different database and table middleware?
This is actually to see which middleware you know about sub-databases and tables, and what are the advantages and disadvantages of each middleware? Then which middleware have you used for sub-database and sub-table.

The more common ones include:

Cobar
TDDL
Atlas
Sharding-jdbc
Mycat
Cobar
Developed and open sourced by the Ali b2b team, it belongs to the proxy layer solution, which is between the application server and the database server. The application accesses the Cobar cluster through the JDBC driver. Cobar decomposes the SQL according to the SQL and sub-database rules, and then distributes it to different database instances in the MySQL cluster for execution. It can be used in the early years, but it hasn't been updated in recent years, and it's basically useless. It's almost abandoned. And it does not support operations such as read-write separation, stored procedures, cross-database joins, and paging.

TDDL
The solution developed by the Taobao team belongs to the client layer. It supports basic crud syntax and separation of reading and writing, but does not support syntax such as join and multi-table query. At present, it is not used much, because it also relies on Taobao's diamond configuration management system.

Atlas
360 is open source and belongs to the proxy layer solution. It was used by some companies in the past, but there is indeed a big problem that the latest maintenance of the community is 5 years ago. Therefore, there are basically very few companies used now.

Sharding-jdbc
Dangdang is open source, which belongs to the client layer solution, yes the client layer solution, and also provides the proxy layer solution Sharding-Proxy. Indeed before use is still relatively more, because SQL syntax support will be more, not too restrictive, and as of 2019.4 has been introduced to a version that supports sub-library sub-table, separate read and write, id distributed generation, flexible Affairs (maximum Efforts to serve type affairs, TCC affairs). And it is true that there will be more companies used before (this company is registered on the official website, you can see that from 2017 to the present, many companies are using it), and the community has been developing and maintaining it. It is relatively active, and personally thinks it is a plan that can be chosen now . ShardingSphere ShardingSphere 4.0.0-RC1

Mycat
Based on the transformation of Cobar, it belongs to the proxy layer solution. The supported functions are very complete, and it should be a very popular and constantly popular database middleware. The community is very active, and some companies are beginning to use it. But compared to Sharding jdbc, he is younger and has less experience.

Summarize
In summary, the current recommendations are Sharding-jdbc and Mycat, both of which can be considered.

The advantages of Sharding-jdbc's client-layer solution are that it does not need to be deployed, has low operation and maintenance costs, does not require secondary forwarding requests at the proxy layer, and has high performance . Each system needs to couple the dependency of Sharding-jdbc;

The disadvantage of Mycat's proxy layer solution is that it needs to be deployed , and it needs to operate and maintain a set of middleware by itself. The operation and maintenance cost is high, but the advantage is that it is transparent to each project . If you encounter upgrades, you can do it from your own middleware. NS.

Generally speaking, these two schemes can actually be used, but I personally recommend that small and medium-sized companies choose Sharding-jdbc. The client-layer solution is light and low in maintenance costs. It does not require additional manpower, and the system complexity of small and medium-sized companies will be reduced. It’s a bit lower and there are not so many projects; but for medium and large companies, it’s better to use proxy-layer solutions like Mycat, because large companies may have many systems and projects, large teams and sufficient personnel, so it’s best to get individuals to research. And maintain Mycat, and then a large number of projects can be used directly and transparently.

How do you specifically split the database vertically or horizontally?
The meaning of horizontal split is to get the data of one table into multiple tables in multiple libraries, but the table structure of each library is the same, but the data in each library table is different, and all libraries The data in the table add up to all the data. The meaning of horizontal split is to evenly put data in more libraries, and then use multiple libraries to carry higher concurrency, and use the storage capacity of multiple libraries to expand.

database-split-horizon

A vertical split means, is put a lot of table field to be split into multiple tables , or a plurality of up library . The structure of each library table is different, and each library table contains some fields. In general, would highly less access frequency field to go into a table , then the more access to low frequency fields into another table to go . Because the database is cached, the fewer row fields you access frequently, the more rows you can cache in the cache, and the better the performance. This is generally done more on the surface level.

database-split-vertically

This is actually quite common, not necessarily as I said, many of you may have done it yourself, and take apart a large form, the order form, the order payment form, and the order product form.

There is also table-level splitting , that is, to divide a table into N tables, which is to control the data volume of each table within a certain range to ensure the performance of SQL. Otherwise, the larger the amount of data in a single table, the worse the SQL performance. Generally it is about 2 million lines, not too much, but it depends on how you do it. It may also be 5 million or 1 million. The more complex your SQL, the better the number of rows in a single table.

Well, regardless of sub-database or sub-table, the database middleware mentioned above can be supported. Basically, those middleware can do your sub-database and table, the middleware can automatically route to the corresponding library according to the value of a certain field you specify , such as userid , and then automatically route to the corresponding table. .

You have to think about how to divide the database and tables in your project? Generally speaking, for vertical splitting, you can do it at the table level, and split some tables with very many fields; for horizontal splitting, you can say that the concurrent load cannot be carried, or the amount of data is too large to carry the capacity. , You have to split it, according to what field to split, you think about it; split the table, you think about it, if you even split it into each library, the concurrency and capacity are ok, but the table of each library is still If it is too large, then you can divide the table and separate the table to ensure that the amount of data in each table is not very large.

And there are two ways to sub-database and sub-table :

One is divided according to the range, which is a piece of continuous data in each library. This is generally based on, for example, the time range , but this is generally less used because it is prone to hot issues, and a large amount of traffic is placed in the latest. The data is up.
Or it is evenly distributed according to a certain field hash, which is more commonly used.
According to the range, the advantage is that it is easy to expand, because you only need to prepare and prepare a library for each month. When it comes to a new month, naturally, a new library will be written; Disadvantages, but most of the requests are to access the latest data. The actual production use range depends on the scene.

The advantage of hash distribution is that it can evenly distribute the data volume and request pressure of each library; the disadvantage is that expansion is more troublesome, and there will be a data migration process. The previous data needs to be recalculated and the hash value is redistributed to different libraries. Or table.