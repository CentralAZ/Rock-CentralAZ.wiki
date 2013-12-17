
## Regarding AntiXSS Efforts

According to [MSDN best practices](http://msdn.microsoft.com/en-us/security/aa973814.aspx), encoding should only happen just prior to being sent to the browser:

> Q. Can I encode the input and store it in a data store?

> A. No, encoding should be performed just before the input is sent to the browser and if input is encoded using HtmlEncode then it cannot be used in other contexts such as JavaScript or Url etc.

Therefore, depending on the scenario, use either scrub using `Microsoft.Security.Application.Sanitizer.GetSafeHtmlFragment( string )` or encode using `HttpUtility.HtmlEncode( string )` after retrieving data from an Entity.

The following table illustrates the effect using each approach:

  Input                 | GetSafeHtmlFragment          |  HtmlEncode               
-----------------       | ------------------------     | -----------------------
 `<b>bold</b>`          | bold                         | `&lt;b&gt;bold&lt;/b&gt;`
 `Hi, I'm Joe.        ` | `Hi, I'm Joe.              ` | `Hi, I&#39;m Joe.    `
 `It's "Good" & safe  ` | `It's &quot;Good&quot; &amp; safe` | `It&#39;s &quot;Good&quot; &amp; safe` 
 `<img src="foo">     ` | `                          ` | `&lt;img src=&quot;foo&quot;&gt;` 
 `<script>alert('hacked')</script>` | `          ` | `&lt;script&gt;alert(&#39;hacked&#39;)&lt;/script&gt;`

 