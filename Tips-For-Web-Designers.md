This page contains various tips and tricks for web designers.

# Block Tips
## Page Navigation
When working with the page navigation block you may run into situations where the pages you think should be display are not.  Below are a few tips to help you resolve these issues.
* First it's always a good idea to enable debug mode on the block to review the actual XML being returned from the database.  This will help you decided if you have a possible problem with your settings or the transformation of XML to HTML using XSLT.
* Remember that the menu takes into account who is logged in and the security of the pages.  Be sure to double-check the security of the pages considering you audience.
* If pages are not being displayed check the "Show Child Pages" setting of the parent page is enabled.