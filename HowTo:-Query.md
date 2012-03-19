This HowTo is based on this [table definition](https://github.com/cinovo/de.cinovo.q.connector/wiki/HowTo:-Schema)

## Synchronous
We want to get **all data** out of our table. So we have to write a select query in q-sql? No:) You don't need q-sql. Just java. Have a look:
<pre><code>// static table definition
final MyTable table = MyTable.get();

// create select
final Select select = table.select()
	.column(table.sym())
	.column(table.time())
	.column(table.size())
	.column(table.price())
	.build();

// connect to kdb+
final KXConnectorSync kx = KXConnectorFactory.create("localhost", 5011);
kx.connect();

// execute select and print the result
final Result result = kx.select(select);
for (final TableRow row : table.read(result)) {
	System.out.println(row.get(table.time()));
	System.out.println(row.get(table.sym()));
	System.out.println(row.get(table.price()));
	System.out.println(row.get(table.size()));
}

// close connection
kx.disconnect();</code></pre>

## Asynchronous
Not yet supported! Sorry...