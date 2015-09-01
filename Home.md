FireQuery
=========

Firefox plugin for jQuery development. This add-on is built on top of native developer tools in Firefox. [Firebug 3](https://github.com/firebug/firebug.next) isn't required, but some of the screen-shots below show how native developer tools look like when Firebug theme is activated.

Try it for yourself:

1. Install [FireQuery](https://github.com/firebug/firequery/releases)
2. Load `http://getfirebug.com/`
3. Execute `$('span')` on Console panel Command line.
4. Check out the `jQuery` object logged in the Console panel.

You can also use this online [test page](http://softwareishard.com/firequery/test1/).

Elements with [jQuery data](http://api.jquery.com/data/) associated display a little envelop &#9993; in the Console panel. You can inspect the data by clicking on the envelop. Notice also the `jQuerify` button in the Console panel toolbar. This button can be used to load jQuery into any page.

![](https://raw.githubusercontent.com/firebug/firequery/master/docs/images/console.png)

The Inspector panel also displays the envelop icon &#9993; for elements with jQueryData. Clicking the icon opens a popup with details. See screenshots showing Firebug, Dark and Light themes below.

![](https://raw.githubusercontent.com/firebug/firequery/master/docs/images/inspector-firebug.png)

![](https://raw.githubusercontent.com/firebug/firequery/master/docs/images/inspector-dark.png)

![](https://raw.githubusercontent.com/firebug/firequery/master/docs/images/inspector-light.png)

License
-------
FireQuery is free and open source software distributed under the
[BSD License](https://github.com/firebug/firequery/blob/master/license.txt).

Hacking on FireQuery
--------------------
* See FireQuery [Developer Guide](https://github.com/firebug/firequery/wiki/Developer-Guide)
* Report an [issue](https://github.com/firebug/firequery/issues)

Further Resources
-----------------
* DevTools Extension Examples: https://github.com/mozilla/addon-sdk/tree/devtools/examples
