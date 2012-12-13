Rock has a collection of fantastic UI controls that will help you develop blocks much quicker than if you has to write everything from scratch.

# `Rock:Grid`
The Rock Grid makes it a breeze to quickly display your entity lists.

![Rock Grid](Attachments/UI-Toolkit/rock-grid.png)

## Add `<new>`
Set the Grid's `Actions.IsAddEnabled` to true to enable the Add icon on the grid toolbar. Add your custom handler to the grid's `Actions.AddClick` hander as shown in the example below.

## Export to Excel
This generates a native XLSX file.  If the grid's `Caption` property is set it will be used for the filename.  There is a property on the grid `ShowActionExcelExport` that allows the developer to disable the display of the icon.

Set the Grid's `Actions.IsExcelExportEnabled` to false to prevent the default Export to Excel functionality.

## Reordering
Tap into the grid's drag-and-drop reordering capabilities by binding your custom reorder handler to the grid's `GridReorder` event handler.  Since the Rock.Data.Service has a `Reorder()` method, any entity service class that inherits from `Service<t>` can easily have its items reordered.

```csharp
protected override void OnInit( EventArgs e )
{
    // ...
    gMyGrid.GridReorder += gMyGrid_GridReorder;
    gMyGrid.Actions.IsAddEnabled = true;
    gMyGrid.Actions.AddClick += gMyGrid_Add;
}

void gMyGrid_GridReorder( object sender, GridReorderEventArgs e )
{
    // ...
    Service.Reorder( mylist, e.OldIndex, e.NewIndex, CurrentPersonId );
    BindGrids();
}

void gMyGrid_Add( object sender, EventArgs e )
{
    ShowEdit( 0 ); // a method that builds a form for your entity/item
}

```

## Styling Rock:Grid

### Full / Light Theme

In addition to the three classes (`grid-table`, `table-bordered`, and `table-stripped`; see [Bootstrap Base CSS Tables](http://twitter.github.com/bootstrap/base-css.html#tables)) used to style the Grid,  there are two other classes (`full` and `light`) which are used based on the grid type (`GridDisplayType`).

Additionally, setting the `DisplayType` property of the grid to "Light" will create a simplified grid without a heavy header or footer.

```aspx-cs
    <Rock:Grid ID="gMarketingCampaignAudiencesPrimary" runat="server" DisplayType="Light">
        <Columns>
            <asp:BoundField DataField="Name" HeaderText="Primary Audience" />
            <Rock:DeleteField OnClick="gMarketingCampaignAudiences_Delete" />
        </Columns>
    </Rock:Grid>
```

![A "Light" Rock Grid from the MarketingCampaigns block](Attachments/UI-Toolkit/rock-grid-light.png)

### Grid Modal Alerts
The Rock Grid uses [bootbox](http://bootboxjs.com/) which uses Twitter Bootstrap Modals for things like delete confirmation, etc.  Therefore theme makers will be able to style the modals to suite their needs.