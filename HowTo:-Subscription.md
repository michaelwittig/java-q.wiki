## What is a subscription?
kdb+tick brings a mechanism to publish/subscribe data. Mostly you will publish parts of a table. Other Q processes can open a connection to the publisher and subscribe for interessting data. More iinformation is given [here](http://www.kx.com/q/d/tick.htm).

## Code
1. Define the listener.
<pre><code>
KXConnectorListener listener = new KXConnectorListener() {
  @Override
  public void exception(KXException e) {
    // ...
  }
  @Override
  public void error(KXError e) {
    // ...
  }
  @Override
  public void dataReceived(String handle, KXTable data) {
    System.out.println(data);
  }
};
</code></pre>
2. Create and start the connector
<pre><code>
KXConnector c = KXConnectorFactory.create(listener , "localhost", 5010, true);
c.connect();
</code></pre>
3. Subscribe to trades and quotes for the Smbols FGBL, FGBM and FGBS.
<pre><code>
c.subscribe("MyFirstSub", new String[] {"trades", "quotes"}, new String[] {"FGBL", "FGBM", "FGBS"});
</code></pre>
4. Just wait a couple of seconds and then close the connection.
<pre><code>
Thread.sleep(1000 * 1000);
c.disconnect();
</code></pre>