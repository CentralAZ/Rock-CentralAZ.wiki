**********************************************
**NOTICE**!

THIS DOCUMENT IS SCHEDULED FOR DELETION. 

You can find this material in the [101 Launchpad book](http://www.rockrms.com/Rock/Book/16/16).
**********************************************

Rock has a breadcrumb system which understands the normal parent-child page hierarchy and will render a navigation breadcrumb as you'd expect. You can also control the breadcrumb trail and extend it further as your data/model requires.

For example, consider the case of the Ad Campaigns block (Tool->Ad Campaigns). As you click on one of the sample items, you'll notice that the last item in the breadcrumb trail changes to the name (title) of the item you clicked.  

![](Attachments/Breadcrumbs/breadcrumb-example2.png)

Also notice as you continue to click down into one of the "Ad Type" items listed at the bottom of the campaign you're viewing, you are redirected to a page that handles the details for that ad-type item but the title of the campaign is still in the breadcrumb and it's navigable.

![](Attachments/Breadcrumbs/breadcrumb-example3.png)

This is possible by overriding the `GetBreadCrumbs( PageReference pageReference )` method in your block.

## Override GetBreadCrumbs

Your `GetBreadCrumbs()` implementation will use the given page reference to get the id of the item in question, use that id to get that item's title, and then add a `new BreadCrumb()` onto a list of breadcrumbs that is returned to the caller.

You can see this happening in the MarketingCampaignDetail block:

```csharp
        public override List<BreadCrumb> GetBreadCrumbs( PageReference pageReference )
        {
            var breadCrumbs = new List<BreadCrumb>();

            int id = int.MinValue;
            if ( int.TryParse( PageParameter( pageReference, "marketingCampaignId" ), out id ) )
            {
                var service = new MarketingCampaignService();
                var item = service.Get( id );
                if ( item != null )
                {
                    breadCrumbs.Add( new BreadCrumb( item.Title, pageReference ) );
                }
                else
                {
                    breadCrumbs.Add( new BreadCrumb( "New Marketing Campaign", pageReference ) );
                }
            }

            return breadCrumbs;
        }
```

## Controlling Page Breadcrumbs Display Settings

Breadcrumbs can be disabled on a page and you can also control other aspects of the breadcrumbs under the Page Properties -> Display Settings.

![](Attachments/Breadcrumbs/s_page-properties.png)
