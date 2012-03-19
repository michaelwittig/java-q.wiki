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