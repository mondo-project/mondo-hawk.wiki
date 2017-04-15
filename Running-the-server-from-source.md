In order to run the server products from the sources, you need to first install the [[Dependencies]] and follow the [[basic steps|Running from source]] for running Hawk from source. Once you have done that, to run the server product, you should open the relevant `.product` file. The editor will look like this one:

![Server product editor](https://raw.githubusercontent.com/mondo-project/mondo-hawk/master/docs/hawk-server-product.png)

You should use one of the buttons highlighted in red (the triangle "Run" button or the bug-like "Debug" button) to run the product for the first time. It may fail, due to the slightly buggy way in which Eclipse produces the launch configuration from the product. If you see this:

```
!ENTRY org.eclipse.osgi 4 0 2017-04-15 13:51:14.444
!MESSAGE Application error
!STACK 1
java.lang.RuntimeException: No application id has been found.
```

That means you need to tweak the launch configuration a bit. Shutdown the server by entering `shutdown` and then `close` in the "Console" view, and then open the "Run" menu and select "Run Configurations...". Select the relevant "Eclipse Application" launch configuration and go to the "Plug-ins" section:

![Plugins section in launch configuration](https://raw.githubusercontent.com/mondo-project/mondo-hawk/master/docs/hawk-server-product-plugins.png)

Click on "Add Required Plugins": you'll notice that it adds quite a few things. Click on "Run" now: it should work fine. Eventually, you should see this text:

```
Welcome to the Hawk Server!
List available commands with 'hserverHelp'.
Stop the server with 'shutdown' and then 'close'.
```

You are done! You can also use "Debug" to track bugs in the server itself.