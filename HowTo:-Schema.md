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

## HowTo: Add a column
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

## HowTo: Acces the table / a column
<pre><code>Table table = MyTable.get(); // get the table
System.out.println(table.sym.getName()); // get the sym column</code></pre>