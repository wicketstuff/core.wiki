> **Deprecated:** this page is no longer maintained, and this module is not part of the current Wicket Stuff releases. The current modules and their documentation are at **[wicketstuff.org/#modules](https://wicketstuff.org/#modules)**.

This project is an integration between [Apache Wicket](http://wicket.apache.org/) and Mozilla [BrowserId](https://browserid.org/).

# Usage
By simply including org.wicketstuff.browserid.BrowserIdPanel in your page you'll be able to sign in and out with BrowserId. As default UI widget for "Sign In" button will be used one of the images provided by BrowserId. For "Sign Out" a simple AjaxLink is used. Both widgets can be customized by overriding the proper methods of BrowserIdPanel.

org.wicketstuff.browserid.SessionHelper can be used to check whether there is an authenticated user, to log in or log out.