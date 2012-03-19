# HowTo: Schema

A simple approach is to create a Java class, extend ATable to get some basic functionality and make the class a singleton. So what? You like to read code, here it comes:
<pre><code>public final class MyTable extends ATable {
	/** Instance. */
	private static final MyTable INSTANCE = new MyTable();

	/**
	 * @return Instance
	 */
	public static MyTable get() {
		return INSTANCE;
	}

	/** Prevent the instanciation of this class from outside. */
	private MyTable() {
		super("mytable");
	}
}</code></pre>
Okay. A table without columns doesn't make a lot of sense, so we need to add columns:

## HowTo: Add a column
Let's assume we want to have four columns. We must provide the type and name for every column!

**What types are available:**

* SymbolColumn
* FloatColumn
* RealColumn
* IntegerColumn
* LongColumn
* TimeColumn
* TimestampColumn

_The types are named equal to the types in q!_

So. let us add the columns to our table:
<pre><code>public final class MyTable extends ATable {

	[...]Stuff from above[...]

	/** Time. */
	public final TimeColumn time = new TimeColumn("time");

	/** Sym. */
	public final SymbolColumn sym = new SymbolColumn("sym");

	/** Price. */
	public final FloatColumn price = new FloatColumn("price");

	/** Size. */
	public final IntegerColumn size = new IntegerColumn("size");

	/** */
	private MyTable() {
		super("mytable");
		this.addColumn(this.time);
		this.addColumn(this.sym);
		this.addColumn(this.price);
		this.addColumn(this.size);
	}
}</code></pre>
Great! Now we have defined our table. Next step is to acces the table schema, so we will have a look:

## HowTo: Acces the table / a column
It is good practice to get the table and then operate on the table and get the columns.
<pre><code>Table table = MyTable.get(); // get the table
System.out.println(table.sym.getName()); // get the sym column</code></pre>

## Code
[MyTable example](https://github.com/cinovo/de.cinovo.q.connector/blob/master/de.cinovo.q.connector/demo/de/cinovo/q/connector/demo/tabledefinition/MyTable.java)