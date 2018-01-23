Rock has a collection of fantastic UI controls that will help you develop blocks much quicker than if you had to write everything from scratch.  This toolkit is quickly becoming one of the coolest features for Rock developers.

> NOTE: Just quickly scan through this page to familiarize yourself with all UI controls that are available and refer back to it later.



# `Rock:AccountPicker`

This is a control for picking a financial account (fund) from hierarchy of Financial Account entities.

```aspx-cs
    <Rock:AccountPicker ID="apFund" runat="server" Label="Fund" Required="True" />
```

![Rock:AccountPicker](Attachments/UI-Toolkit/rock-fundpicker-example.png)


You can also require that a value be selected by setting `Required="true"`.

You can programmatically set the value of the selected fund using the `SetValue( int? id )` or `SetValue( Fund fund )` method.

When fetching the selected value using the `SelectedValue` property, if nothing has been selected by the user the value will be `Rock.Constants.None.IdValue`.

```csharp
    apFund.SetValue( 23 );
    var fund = apFund.SelectedValue;
```


# `Rock:AttributeEditor`

Attributes are a key part of Rock [[Entities|Entities-(General)]].  This reusable control provides you with a standard mechanism for editing the attributes associated with your entity.  It will generate a form necessary to add/edit an attribute. The AttributeEditor is pretty sophisticated and can handle all the possible FieldTypes supported by Rock.

![Rock:AttributeEditor](Attachments/UI-Toolkit/s_rock-attribute-editor2.png)


You'll probably want to wrap it in a panel and make it visible when appropriate.

```aspx-cs
    <asp:Panel ID="pnlGroupTypeAttribute" runat="server" Visible="false">
        <Rock:AttributeEditor ID="edtGroupTypeAttributes" runat="server"
            OnSaveClick="btnSaveGroupTypeAttribute_Click"
            OnCancelClick="btnCancelGroupTypeAttribute_Click" />
    </asp:Panel>
```

You'll need to implement handlers for `OnSaveClick` and `OnCancelClick` -- the later namely to hide the AttributeEditor and show whatever you were showing before the user started editing the attribute.

As shown in this example save handler code, you should pass an attribute to the AttributeEditor's `GetAttributeProperties( Attribute )` method and verify that it's valid (`IsValid`) before you save anything.

```csharp
    protected void btnSaveGroupTypeAttribute_Click( object sender, EventArgs e )
    {
        Rock.Model.Attribute attribute = new Rock.Model.Attribute();
        edtGroupTypeAttributes.GetAttributeProperties( attribute );

        // Controls will show warnings
        if ( !attribute.IsValid )
        {
            return;
        }

        // In this example we're only updating viewstate list (Rock.Web.UI.ViewStateList)
        // as a temporary measure and will actually save all the attributes later when
        // the user presses the save button to save the actual entity item.
        GroupTypeAttributesState.RemoveEntity( attribute.Guid );
        GroupTypeAttributesState.Add( attribute );

        pnlDetails.Visible = true;
        pnlGroupTypeAttribute.Visible = false;

        BindGroupTypeAttributesGrid();
    }
```

> NOTE: Take a look at the GroupTypeDetail.ascx.cs block to see a fully working implementation.


# `Rock:Badge`

This is a mostly standard [Bootstrap badge](http://getbootstrap.com/components/#badges).  We say mostly standard because we added the ability to control the color of the badge via the `BadgeType` property (danger, warning, success, info) similar to the old [Boostrap 2.3 labels and badges](http://getbootstrap.com/2.3.2/components.html#labels-badges).

![Rock:Badge](Attachments/UI-Toolkit/rock-badge-example.png)

```aspx-cs
    <Rock:Badge ID="badge" runat="server" BadgeType="Important" ToolTip="you have 6 unread messages" Text="6"></Rock:Badge>
```


# `Rock:BootstrapButton`

Creates a [Bootstrap Button](http://getbootstrap.com/javascript/#buttons) which will disable itself upon click. (Useful for those cases when you really don't want the user to click more than once.)  You can control the text that is displayed once the button has been clicked via the `DataLoadingText` property.

![Rock:BootstrapButton](Attachments/UI-Toolkit/rock-bootstrapbutton-example.gif)

```aspx-cs
     <Rock:BootstrapButton ID="btnSave" runat="server" Text="Save" DataLoadingText="Saving..."
      CssClass="btn btn-primary" OnClick="btnSave_Click" />
```

You can also include font icons (such as the spinner) by including the correct markup in the `DataLoadingText` property:

```aspx-cs
   DataLoadingText="<i class='icon-spinner icon-spin icon-large'></i> Saving"
```


# `Rock:ButtonDropDownList`

ButtonDropDownList generates a nice, clean, [Bootstrap Button Dropdown Menu](http://getbootstrap.com/components/#btn-dropdowns).

![Rock:ButtonDropDownList](Attachments/UI-Toolkit/rock-buttonddropdownlist-example.png)

```aspx-cs
    <Rock:ButtonDropDownList ID="ddlList" runat="server" />
```

You can manually bind the list's `Items` collection or data bind it as normal:

```csharp
    ddlList.Items.Clear();
    ddlList.Items.Add( new ListItem( "Sample 1", "7" ) );
    ddlList.Items.Add( new ListItem( "Sample 10", "11" ) );
    ddlList.Items.Add( new ListItem( "Sample 150", "13" ) );
    ddlList.Items.Add( new ListItem( "Sample 2500", "17" ) );
    ddlList.SelectedValue = "13";

    // or via normal data-binding...
    ddlList.DataSource = new Rock.Model.CategoryService().Queryable()
        .OrderBy( a => a.Name ).ToList();
    ddlList.DataValueField = "Id";
    ddlList.DataTextField = "Name";
    ddlList.DataBind();
```

You can **set** the selected item by value using the `SelectedValue` property and you can **get** the selected item's value using the `SelectedItem.Value` property:

```csharp
    // Set selected item by value
    ddlList.SelectedValue = "13";

    // Get selected value
    var selectedValue = ddlList.SelectedItem.Value;
```

You can also enable auto-postback of selection change by setting a handler for the `OnSelectionChanged` property.

```aspx-cs
    <Rock:ButtonDropDownList ID="ddlWithPostBack" runat="server"
        OnSelectionChanged="ddlWithPostBack_SelectionChanged"/>
```

```csharp
    protected void ddlWithPostBack_SelectionChanged( object sender, EventArgs e )
    {
        var text = ddlWithPostBack.SelectedItem.Text;
        var value = ddlWithPostBack.SelectedItem.Value;
    }
```


# `Rock:CampusPicker`

The CampusPicker generates a checkbox list to enable selection of zero or more campuses.

```aspx-cs
    <Rock:CampusPicker ID="cpCampuses" runat="server" />
```

![Rock:CampusPicker](Attachments/UI-Toolkit/rock-campuspicker-example.png)

You can bind it by setting its `Campuses` property like this:

```csharp
    cpCampuses.Campuses = campusService.Queryable().OrderBy( a => a.Name ).ToList();
```

To set the selected items, use the `SelectedCampusIds` property setting it to a list of integers.  Here's an example taken from the MarketingCampaignDetail block:

```csharp
    cpCampuses.SelectedCampusIds = marketingCampaign.MarketingCampaignCampuses
      .Select( a => a.CampusId ).ToList();
```


# `Rock:Captcha`

Creates a [reCAPTCHA](https://developers.google.com/recaptcha/) which will verify that the user is a person and not a robot. (Useful for forms or other blocks where you intend a user to submit text.)  The control can be marked as non-required to indicate that the user _may_ fill it out to verify they are a real person but would not be required to do so. This in particular would be advantageous in cases where you want to auto-approve a post from a verified real person.

![Rock:Captcha](Attachments/UI-Toolkit/rock-captcha-example.png)

```aspx-cs
     <Rock:Captcha ID="cpCaptcha" runat="server" Required="true" Label="Verification" />
```

When processing any event where you want to be sure it was a real person that submitted the form you should call the following method to ensure that the captcha was actually valid:

```csharp
    bool isValid = cpCaptcha.IsResponseValid();
```

Before displaying the captcha control, you should call it's `.IsAvailable` property to determine if the captcha system is available on this Rock install. The admin must configure the captcha system first before it can be used. If the captcha is optional then you can just do something simple like:

```csharp
    cpCaptcha.Visible = cpCaptcha.IsAvailable;
```

Otherwise if it is required for proper operation of your block then you should display an error message to the user informing them that they must configure the captcha system to use your block.


# `Rock:CategoryPicker`

This gives your users the ability to select a category from a tree style view of categories.

```aspx-cs
    <Rock:CategoryPicker ID="cpCategory" runat="server" Label="Parent Category" />
```

![Rock:CategoryPicker](Attachments/UI-Toolkit/rock-categorypicker-example.png)

When using the category picker with an entity that has a category, specify the entity type using the `CategoryEntityTypeName` property.  That will cause the category picker to only list the right kind of categories.

You can also require a value be selected by setting `Required="true"`.

```aspx-cs
    <Rock:CategoryPicker ID="cpCategory" runat="server" Label="Category"
        Required="true" CategoryEntityTypeName="Rock.Model.PrayerRequest"/>
```

![Rock:CategoryPicker2](Attachments/UI-Toolkit/rock-categorypicker-example2.png)

When fetching the selected value using the `SelectedValue` property, if nothing has been selected by the user the value will be `Rock.Constants.None.IdValue`.

# `Rock:ConfirmPageUnload`

Use this control when you want to ensure that the person intentionally wants to leave the page without saving any changes they have made.

![Rock:ConfirmPageUnload](Attachments/UI-Toolkit/rock-confirmpageunload-example.png)

```aspx-cs
    <Rock:ConfirmPageUnload ID="confirmExit" runat="server" ConfirmationMessage="Changes have been made to this family that have not yet been saved." Enabled="false" />
```

> NOTE: You should enable the control (confirmExit.Enabled = true) whenever or wherever you know something has changed on the form.

Then, you'll need to clear the confirmation on the client side of your "save" button similar to this:

```aspx-cs
    <asp:LinkButton ID="btnSave" runat="server" Text="Save" CssClass="btn btn-primary" OnClick="btnSave_Click" OnClientClick="javascript:disableConfirmation();" />

    <script>
    // Need to set the value of the confirmation's rendered hidden field prior to postback,
    // since the save is doing a Redirect and even though confirmation is disabled by the save,
    // that information is not rendered when returning with a redirect.
    // If validation fails during the save, the confirmation will be re-enabled (and rendered
    // correctly without the redirect)
    function disableConfirmation() {
        $('#<%=confirmExit.ClientID%>').val('');
    }
    </script>
```



# `Rock:DataDropDownList`

DataDropDownList generates a simple dropdown list.

![Rock:DataDropDownList](Attachments/UI-Toolkit/rock-datadropdownlist-example.png)

```aspx-cs
    <Rock:DataDropDownList ID="ddlFrequencyType" runat="server"
      SourceTypeName="Rock.Model.FinancialPledge, Rock"
      PropertyName="PledgeFrequencyValueId"/>
```

Your can bind to the DataDropDownList using the `BindToDefinedType()` method shown in this example:

```csharp
    var frequencyTypeGuid =
        new Guid( Rock.SystemGuid.DefinedType.FINANCIAL_PLEDGE_FREQUENCY );
    ddlFrequencyType.BindToDefinedType( DefinedTypeCache.Read( frequencyTypeGuid ) );
```

If you add an "optiongroup" attribute to your ListItems the DropDownList will render an optiongroup grouping for you:

![Rock:DataDropDownList](Attachments/UI-Toolkit/rock-datadropdownlist2-example.png)

Use the `SetValue` method when setting the selected value as this special extension method properly handles the case where the selected item is not in the list's current set of items.

```csharp
   ddlMyList.SetValue( someIdOrGuid );
```

# `Rock:DataTextBox`

This control renders a label, text box, and data-validation control.

```aspx-cs
  <Rock:DataTextBox ID="tbSourceSQL" runat="server" LabelText="Source SQL"
      SourceTypeName="Rock.Model.Metric, Rock" TextMode="MultiLine" Rows="3"
      PropertyName="SourceSQL" />   
```

And because it inherits from the [Rock:RockTextBox](UI-Toolkit#rockrocktextbox) you can also use the `PrependText` and `AppendText` properties to include text at the start and end of the field.


# `Rock:DateTimePicker`

This is a standard element for picking a valid date or date time.

```aspx-cs
    <Rock:DateTimePicker ID="dpStartDate" runat="server" Label="Start Date"
        DatePickerType="Date" Required="true" />
```

![Rock:DateTimePicker2](Attachments/UI-Toolkit/rock-datetimepicker-example2.png)

Set the `DatePickerType` property to "Date" for selecting only the date portion of a DateTime.

> NOTE: At a later date we're expecting to also support an option for also selecting time.

You can also require that a value be selected by setting `Required="true"`.

You can set or get the value of the selected date using the `SelectedDateTime` property.

When fetching the selected date using the `SelectedDateTime` property, if nothing has been selected the value will be `null`.

```csharp
    dpStartDate.SelectedDateTime = DateTime.Now.AddDays( 2 );
```


# `Rock:FileUploader`

This control (primarily intended for use with non-image files) is wrapper of the excellent, easy to use [Kendo UI Upload widget](http://docs.kendoui.com/api/web/upload) but we've made it even easier for developers too.

![Rock:FileUploader](Attachments/UI-Toolkit/rock-fileuploader-example1.png)

As soon as the user selects the file, it's automatically uploaded and stored in Rock.

![Rock:FileUploader2](Attachments/UI-Toolkit/rock-fileuploader-example2.png)

```aspx-cs
    <Rock:FileUploader ID="fsFile" runat="server" Label="Upload New File"
        OnFileUploaded="fsFile_FileUploaded"
 />
```

Using the `BinaryFileService()`, you can get a reference to the file that was saved as illustrated in this example OnFileUploaded handler:

```csharp
    protected void fsFile_FileUploaded( object sender, EventArgs e )
    {
        var binaryFileService = new BinaryFileService();
        var binaryFile = binaryFileService.Get(fsFile.BinaryFileId);
        if ( binaryFile != null )
        {
            // do something with the file
        }
    }
```

> NOTE: Remember, if you are going to use the BinaryFileService() class and another data *Service class, you will need to wrap your code in a `using (new Rock.Data.UnitOfWorkScope() ){ // your code }` block.

If you're expecting images to be uploaded, check out the [Rock:ImageUploader](UI-Toolkit#rockimageuploader) described below.


# `Rock:Grid`
The Rock Grid makes it a breeze to quickly display your entity lists.

```aspx-cs
        <Rock:Grid ID="gSites" runat="server" AllowSorting="true" OnRowSelected="gSites_Edit">
            <Columns>
                <asp:BoundField DataField="Name" HeaderText="Name" SortExpression="Name" />
                <asp:BoundField HeaderText="Description" DataField="Description"
                    SortExpression="Description" />
                <asp:TemplateField HeaderText="Domain(s)">
                    <ItemTemplate><%# GetDomains( (int)Eval("Id") ) %></ItemTemplate>
                </asp:TemplateField>
                <asp:BoundField HeaderText="Theme" DataField="Theme" SortExpression="Theme" />
                <asp:BoundField HeaderText="Default Page" DataField="DefaultPageRoute"
                    SortExpression="DefaultPageRoute" />
                <Rock:BoolField DataField="IsSystem" HeaderText="System" SortExpression="IsSystem" />
                <Rock:SecurityField TitleField="Name" />
                <Rock:DeleteField OnClick="gSites_Delete" />
            </Columns>
        </Rock:Grid>
```

![Rock Grid](Attachments/UI-Toolkit/rock-grid.png)

## DataSource Options

Prior to Rock McKinley v4 (1.4.0), you could only use an `IList` and not a `IQueryable` for your DataSource. However as of v4, we've created a new `SetLinqDataSource( queryable )` option.  This was done to improve performance for grids that are binding to large lists.

A v3 IList example from the PageList block:

```aspx-cs
    var qry = pageService.Queryable("Layout")
        .Where( t =>  t.Layout.SiteId == siteId || sitePages.Contains( t.Id ) );
    gPages.DataSource = qry.ToList();
    gPages.DataBind();

```

A v4 IQueryable example taken from WorkflowList block:

```aspx-cs
    var qry = workflows.Select( w => new
    {
        w.Id,
        w.Name,
        Initiator = w.InitiatorPersonAlias.Person,
        Activities = w.Activities.Where( a => a.ActivatedDateTime.HasValue && !a.CompletedDateTime.HasValue
            ).OrderBy( a => a.ActivityType.Order ).Select( a => a.ActivityType.Name ),
        w.CreatedDateTime,
        Status = w.Status,
        IsCompleted = w.CompletedDateTime.HasValue
    } );

    gWorkflows.SetLinqDataSource( qry );
    gWorkflows.DataBind();
```

When using an IQueryable you need to make sure you've sorted first because the grid will only fetch the correct amount of records if paging is enabled (`AllowPaging`).

Also note how an new anonymous object was created for the result select. This is done to further improve performance since only certain properties are needed in the view.


## Enabling Row Hover Description

If you have a description for each row item but you don't want to add it as a column (perhaps because it's too long and would overrun the row), you can use the `DescriptionField` property of the grid.

Consider this example from the GroupTypeList block.  The `DescriptionField` property will bind to the  data-source's `Description` property for each GroupType.

```aspx-cs
        <Rock:Grid ID="gGroupType" runat="server" DescriptionField="Description">
            <Columns>
                ...
            </Columns>
        </Rock:Grid>
```

When the user hovers over a row, the description is displayed:

![](Attachments/UI-Toolkit/rock-grid-descriptionfield-example.png)



## Add `<new>`
Set the Grid's `Actions.ShowAdd` to true to enable the Add icon on the grid toolbar. Add your custom handler to the grid's `Actions.AddClick` handler as shown in the example below.


## Export to Excel
This generates a native XLSX file.  If the grid's `Caption` property is set it will be used for the filename.  There is a property on the grid `ShowActionExcelExport` that allows the developer to disable the display of the icon.

Set the Grid's `Actions.ShowExcelExport` to false to prevent the default Export to Excel functionality.


## Reordering
Tap into the grid's drag-and-drop reordering capabilities by binding your custom reorder handler to the grid's `GridReorder` event handler.  Since the Rock.Data.Service has a `Reorder()` method, any entity service class that inherits from `Service<t>` can easily have its items reordered.

```csharp
protected override void OnInit( EventArgs e )
{
    // ...
    gMyGrid.GridReorder += gMyGrid_GridReorder;
    gMyGrid.Actions.ShowAdd = true;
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


## GridRebind

You also need to implement a `GridRebind` handler for data rebinding:

```csharp
    protected override void OnInit( EventArgs e )
    {
       gMyGrid.GridRebind += gMyGrid_GridRebind;
       //...
```

## Confirm Delete Dialog

If using a DeleteField in a grid but you want to suppress the delete confirmation dialog popup from appearing, set the `ShowConfirmDeleteDialog` property to false.

## Grid Alert

If your grid needs to have an alert notification-box functionality, just add a Rock:NotificationBox with a CSS class of "alert-grid".  This will properly style your alert box once its made visible in your code.

```aspx-cs
    <Rock:NotificationBox ID="nbClosedWarning" CssClass="alert-grid" runat="server"
        NotificationBoxType="Info" Title="Note"
        Text="This batch has been closed and transactions cannot be edited." Visible="false"
        Dismissable="false" />

    <Rock:Grid ID="gMarketingCampaignAudiencesPrimary" runat="server" ... >
        <Columns>
            ...
        </Columns>
    </Rock:Grid>
```

## Responsive Grid Features

+ When adding columns to grids you should now use Rock:RockBoundField instead of asp:BoundField and Rock:RockTemplateField instead of asp:TemplateField.

+ There is a property on all Rock grid column fields called ColumnPriority. This controls when the column will show based on the width of the browser. If you do not provide a value, the column will always show. Also, if you forget and use one of the asp: column field types it will also default to always show.

+ The available column priority values are "Always"(default), "TabletSmall", "Tablet", "DesktopSmall", "Desktop", "DesktopLarge".  Think of it like this: using the value TabletSmall will cause your column to appear once the width becomes the size of a small tablet (or larger).

TIP: It's easy to over think all the cases of when-what-should-show.  We say keep it simple.   Unless you really have something that requires great specificity, only set a few columns with one of the "Desktop" values. That will mean they won't be seen unless the user is on a desktop.


## Styling Rock:Grid

### Full / Light Theme

In addition to the three classes (`grid-table`, `table-bordered`, and `table-striped`; see [Bootstrap Base CSS Tables](http://getbootstrap.com/css/#tables)) used to style the Grid,  there are two other classes (`table-full` and `table-light`) which are used based on the grid's (`DisplayType`). Setting the `DisplayType` property of the grid to "Light" will create a simplified grid without a heavy header or footer.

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


## Rock:GridFilter

The GridFilter provides a standard mechanism for filtering your grid and for retaining the values a user sets in the filter.  By default your grid should 'show everything' and then use filters to reduce the amount of data on the grid.  You should also store the user's filter settings for re-use later.

![](Attachments/UI-Toolkit/s_rock-grid-filter.png)

_An excerpt from the `Financial.ascx` block._

```aspx-cs
<Rock:GridFilter ID="rFilter" runat="server"
OnApplyFilterClick="rFilter_ApplyFilterClick" OnDisplayFilterValue="rFilter_DisplayFilterValue">
  <Rock:DateTimePicker ID="dtStartDate" runat="server" SourceTypeName="Rock.Model.FinancialTransaction, Rock"
    PropertyName="TransactionDateTime" Label="From Date" />
	<Rock:DateTimePicker ID="dtEndDate" runat="server"  SourceTypeName="Rock.Model.FinancialTransaction, Rock"
    PropertyName="TransactionDateTime" Label="To Date" />
	<Rock:RockTextBox ID="txtFromAmount" runat="server" Label="From Amount"></Rock:RockTextBox>
	<Rock:RockTextBox ID="txtToAmount" runat="server" Label="To Amount"></Rock:RockTextBox>
	<Rock:RockTextBox ID="txtTransactionCode" runat="server" Label="Transaction Code"></Rock:RockTextBox>
	<Rock:RockDropDownList ID="ddlFundType" runat="server" Label="Fund Type" />
	<Rock:RockDropDownList ID="ddlCurrencyType" runat="server" Label="Currency Type" />
	<Rock:RockDropDownList ID="ddlCreditCardType" runat="server" Label="Credit Card Type" />
	<Rock:RockDropDownList ID="ddlSrcType" runat="server" Label="Source Type" />
	</Rock:GridFilter>
```


### OnApplyFilterClick

The `OnApplyFilterClick` handler will fire once the user clicks the Apply button in the filter. In your handler you may want to save certain settings as [user's preferences](User-Preferences) and re-bind your grid using the filters.

By calling the filter's `SaveUserPreference(string key, string value)` method with the value of each field, Rock will store the [user's preferences](User-Preferences) for re-use next time they use the filter/grid on this page.

```csharp
  protected void rFilter_ApplyFilterClick( object sender, EventArgs e )
  {
      rFilter.SaveUserPreference( "From Date", dtStartDate.Text );
      rFilter.SaveUserPreference( "To Date", dtEndDate.Text );
      rFilter.SaveUserPreference( "From Amount", txtFromAmount.Text );
      rFilter.SaveUserPreference( "To Amount", txtToAmount.Text );
      // ...
      rFilter.SaveUserPreference( "Source", ddlSrcType.SelectedValue != All.Id.ToString() ?
        ddlSrcType.SelectedValue : string.Empty );

      BindGrid();
}
```

The next time the user views the grid on that page, the filter grid will display the user's previously stored preferences.

![a user's previously stored filter values](Attachments/UI-Toolkit/s_rock-grid-filter-enabled-filters.png)


### OnDisplayFilterValue

Normally the filter will automatically display previously stored filter preferences, however in certain cases the value that is stored is a primary _key_ (i.e., not suitable for displaying).  In this case you should can handle the GridFilter's `DisplayFilterValue` event.

For example, suppose we've got a dropdown list of SourceTypes in our filter which are actually items of a particular [Defined Type](Defined-Types).  To display the _name_ of the selected item in the dropdown list we must convert the stored _key_ value to the proper name as shown in this code snippet from the `Financial.ascx.cs` block.  The event argument's `Key` will be the string you provided when you called `SaveUserPreference`.

```csharp
protected void rFilter_DisplayFilterValue( object sender, Rock.Web.UI.Controls.GridFilter.DisplayFilterValueArgs e )
{
    switch ( e.Key )
    {
        // Handle each user preference as needed
        // ...

        case "Source":
            int definedValueId = 0;
            if ( int.TryParse( e.Value, out definedValueId ) )
            {
                var definedValue = DefinedValueCache.Read( definedValueId );
                if ( definedValue != null )
                {
                    e.Value = definedValue.Name;
                }
            }
            break;
    }
}
```

Notice how the e.Value is parsed and used to fetch the corresponding `DefinedValue` from the cache.  If it was found, the e.Value is set to its `Name` property. This will be a common approach when using [Defined Types](Defined-Types) in any grid filters you create.


### Regarding Yes/No Type Options

When the user has a chance to filter based on a yes/no (boolean) property, it's recommended that you allow them to use a radio-button-list to make their choice with a three option list:

![using radio button list](Attachments/UI-Toolkit/rock-grid-filter-radio-options.png)

With this approach the user can easily choose to see "all" (yes or no), or only the "yes" or only the "no" items.  In this case, you may also choose to use a drop-down-list.  Normally a drop-down-list hides what other choices a user may make but in this case they are fairly intuitive and expected.


# Rock Grid - Custom Data Bound Fields

There are a growing number of custom data-bound fields you can use inside a Rock Grid for more rapid and consistent development.  You simply use them inside a Rock:Grid as you would standard data bound grid controls and bind them to the data item's property using the `DataField`.

```aspx-cs
    <Rock:Grid ID="gGrid" runat="server">
        <Columns>
            <%-- ... Examples ... --%>
            <Rock:BoolField DataField="IsSystem" HeaderText="System"
               SortExpression="IsSystem" />
            <Rock:SecurityField />
        </Columns>
    </Rock:Grid>
```

## Grid `Rock:BadgeField`

The BadgeField will style your field's value into a standard [Bootstrap badge](http://getbootstrap.com/2.3.2/components.html#labels-badges).

```aspx-cs
    <Rock:BadgeField DataField="Blocks.Count" HeaderText="Flag Count"
        SortExpression="Blocks.Count" ImportantMin="0" ImportantMax="0"
        InfoMin="1" InfoMax="1" SuccessMin="2"  />
```

![Rock:BadgeField](Attachments/UI-Toolkit/s_rock-grid-badge-field-example.png)

You can control the badge color (BadgeType) based on the field's value by setting an appropriate *Min and/or *Max value (int) for the Success, Warning, Important (deprecated), and Danger (Rock v4.1) and Info properties as shown above.  If you need more control you can also implement a handler for `OnSetBadgeType` to do something like this:

> :exclamation: v:four: "Important" is being deprecated and "Danger" has been implemented in keeping with Bootstrap standard naming.


```csharp
    protected void Blocks_SetBadgeType( object sender, BadgeRowEventArgs e )
    {
        int blockCount = (int)e.FieldValue;
        if ( blockCount == 0 )
        {
            e.BadgeType = BadgeType.Important;
        }
        else if ( blockCount > 1 )
        {
            e.BadgeType = BadgeType.Success;
        }
        else
        {
            e.BadgeType = BadgeType.Info;
        }
    }
```


## Grid `Rock:BoolField`

The BoolField displays a check-mark (a Bootstrap "ok" icon glyph) when your Boolean value is `true` and displays nothing if it is `false`.

```aspx-cs
    <Rock:BoolField DataField="IsSystem" HeaderText="System" SortExpression="IsSystem" />
```

![Rock:BoolField](Attachments/UI-Toolkit/rock-grid-boolean-field-example.png)


## Grid `Rock:DateField`

This field will render your `DateTime` properties using Rock standard date formatting and will not include the time part of the item's value.

```aspx-cs
    <Rock:DateField DataField="EndDate" HeaderText="End Date" SortExpression="EndDate"/>
```

![Rock:DateField](Attachments/UI-Toolkit/rock-grid-date-field-example.png)


## Grid `Rock:DateTimeField`

This field will render your `DateTime` properties using Rock standard date formatting and will not include the time part of the item's value.

```aspx-cs
    <Rock:DateTimeField DataField="LastRunDateTime" HeaderText="Last Run Date"
      SortExpression="LastRunDateTime" />
```

![Rock:DateTimeField](Attachments/UI-Toolkit/rock-grid-datetime-field-example.png)


## Grid `Rock:DeleteField`

This field adds a standard "delete" button for each item in the grid.  You need to write the OnClick handler to actually perform the delete.

```aspx-cs
    <Rock:DeleteField OnClick="gCampuses_Delete" />
```

![Rock:DeleteField](Attachments/UI-Toolkit/rock-grid-delete-field-example.png)


## Grid `Rock:EditField`

This field adds a standard "edit" button for each item in the grid.

```aspx-cs
    <Rock:EditField OnClick="gGridExample_Edit" />
```

![Rock:EditField](Attachments/UI-Toolkit/rock-grid-edit-field.png)

You need to write the OnClick handler for the edit action.

```csharp
    protected void gGridExample_Edit( object sender, RowEventArgs e )
    {
        // this will be whatever you used for your Grid's DataKeyName
        Guid aGuid = (Guid)e.RowKeyValue;
        ShowEdit( aGuid );
    }
```


## Grid `Rock:EditValueField`

Similar to the Rock:EditField, this is actually intended for use with editing an item's column value.  You can see this used in combination with the `Rock:ModalDialog` in the `Attributes.ascx` block.

```aspx-cs
    <Rock:EditValueField OnClick="rGrid_EditValue" />
```

![Rock:EditValueField](Attachments/UI-Toolkit/rock-grid-editvalue-field.png)

You need to write the OnClick handler for the edit action.

```csharp
    protected void rGrid_EditValue( object sender, RowEventArgs e )
    {
        ShowEditValue( (int)rGrid.DataKeys[e.RowIndex]["id"], true );
    }
```


## Grid `Rock:EnumField`

This field can bind to an entity property that is an `enum`.  For example, consider the Workflow entity's `WorkflowTriggerType` property; it is an enum such as shown here:

```csharp
    public enum WorkflowTriggerType
    {
        PreSave = 0,
        PostSave = 1,
        PreDelete = 2,
        PostDelete = 3
    }
```

When binding in a grid using the `Rock:EnumField` like this:

```aspx-cs
    <Rock:EnumField DataField="WorkflowTriggerType" HeaderText="Type" />
```

It will display the item's enum name value using a 'split on camelCase' and/or 'split on TitleCase' algorithm.

![Rock:EnumField](Attachments/UI-Toolkit/rock-grid-enum-field.png)


## Grid `Rock:ReorderField`

This is a draggable reorder widget that let's the user reorder an entity item's order.

```aspx-cs
    <Rock:ReorderField />
```

![Rock:ReorderField](Attachments/UI-Toolkit/rock-grid-reorder-field.png)

You will need to implement a `GridReorder` handler to deal with the reorder action when it occurs.  Your method can access the `OldIndex` and `NewIndex` values from the `GridReorderEventArgs`.  Consider this simplified example from the `Pages.ascx.cs` block:

```csharp

    protected override void OnInit( EventArgs e )
    {
        base.OnInit( e );
        rGrid.GridReorder += rGrid_GridReorder;
    }

    void rGrid_GridReorder( object sender, GridReorderEventArgs e )
    {
        var pageService = new Rock.Model.PageService();
        var parentPageId = PageCache.Read(RockPage.PageId).ParentPageId;

        // get the list of pages
        var pagesList = pageService.GetByParentPageId( parentPageId ).ToList();
        pageService.Reorder( pagesList, e.OldIndex, e.NewIndex, CurrentPersonId );

        BindGrid();
    }
```


## Grid `Rock:SecurityField`

If your item supports security, adding this column will display a security icon button which will allow the user to set the item's security via a modal popup.

```aspx-cs
    <Rock:SecurityField />
```

![Rock:SecurityField](Attachments/UI-Toolkit/rock-grid-security-field-example.png)

Clicking on the security icon will create a modal popup for editing the items security.

![Rock:SecurityField2](Attachments/UI-Toolkit/s_rock-grid-security-field.png)

To properly use this field, you need to set the EntityType to the appropriate Rock [Entity](Entities-(General)) in your Block's `OnInit` method as seen in this example from the `SiteList.ascx.cs` block:

```csharp
    protected override void OnInit( EventArgs e )
    {
        base.OnInit( e );

        // ...
        SecurityField securityField = gSites.Columns[3] as SecurityField;
        securityField.EntityType = typeof( Rock.Model.Site );
    }
```


## Grid `Rock:ToggleField`

Based on Mattia Larentis' [Bootstrap Switch](http://www.larentis.eu/switch/) project, the ToggleField will generate a modern toggle-style switch that's useful for letting the user change a boolean property inline.  You bind it to your items' property by setting the `DataField` value and you can control the on and off text with the `OnText` and `OffText` respectively.

```aspx-cs
    <Rock:ToggleField DataField="IsApproved" HeaderText="Approval Status"
      CssClass="switch-large" Enabled="True" OnText="yes" OffText="no"
      OnCheckedChanged="gPrayerRequests_CheckChanged" />
```

![Rock:ToggleField](Attachments/UI-Toolkit/rock-grid-toggle-field-example.png)

You will also need to define an `OnCheckedChanged` handler to make the corresponding changes when the user clicks the toggle button.  See the `gPrayerRequests_CheckChanged` handler in the `PrayerRequestList.ascx.cs` block for an example implementation.

By default the field will use the `switch-mini` CSS style, but you can override it by setting the `CssClass` property.

> NOTE: If you need to disable the toggle field based on a users permissions, since their is currently no way to attach your Block's custom security actions (example `[AdditionalActions( new string[] { "Approve" } )]`) into the grid, you will need to disable each toggle field during the grid's `OnRowDataBound` event.  See the `gPrayerRequests_RowDataBound` method in the `PrayerRequestList.ascx.cs` block for an example implementation.


# `Rock:GroupPicker`

This control gives you a simple mechanism for picking a group from the list of groups in Rock.

```aspx-cs
   <Rock:GroupPicker ID="gpGroup" runat="server" Required="false" Label="Parent Group"
     OnSelectItem="gpGroup_SelectedIndexChanged"/>
```

![Rock:GroupPicker](Attachments/UI-Toolkit/rock-grouppicker-example.png)

You can set the selected item by value using the `SetValue( Group )` method and you can get the selected item's id (string) using the `SelectedValue` property or as an in with the `SelectedValueAsInt()` method:

```csharp
    // Set selected item by value
    gpGroup.SetValue( group.ParentGroup );

    // Get selected value (the group id) or get the id value as an int
    string groupIdstring = gpGroup.SelectedValue;
    int groupId = gpGroup.SelectedValueAsInt();
```

You can also enable auto-postback of selection change by setting a handler for the OnSelectItem property.

```csharp
    protected void gpGroup_SelectedIndexChanged( object sender, EventArgs e )
    {
        // Grab the selected item's id and do what ever you need to do
        int? groupId = gpGroup.SelectedValueAsInt();

        // ...
```

# `Rock:HighlightLabel`

This creates a [Bootstrap Label](http://getbootstrap.com/components/#labels) but we've added a few additional custom `LabelType` options to control the color.

![Rock:HighlightLabel](Attachments/UI-Toolkit/rock-highlightLabel-example.png)

```aspx-cs
  <Rock:HighlightLabel ID="hlDefault" runat="server" LabelType="Default" Text="Default" />
  <Rock:HighlightLabel ID="hlPrimary" runat="server" LabelType="Primary" Text="Primary" />
  <Rock:HighlightLabel ID="hlSuccess" runat="server" LabelType="Success" Text="Success" />
  <Rock:HighlightLabel ID="hlInfo" runat="server" LabelType="Info" Text="Info" />
  <Rock:HighlightLabel ID="hlWarning" runat="server" LabelType="Warning" Text="Warning" />
  <Rock:HighlightLabel ID="hlDanger" runat="server" LabelType="Danger" Text="Danger" />
  <Rock:HighlightLabel ID="hlCampus" runat="server" LabelType="Campus" Text="Campus" />
  <Rock:HighlightLabel ID="hlType" runat="server" LabelType="Type" Text="Type" />
  <Rock:HighlightLabel ID="hlCustom" runat="server" LabelType="Custom" CustomClass="danger" Text="Custom" />
```

While you can set the `Text` property to include HTML (such as font icons), you can also do this a little easier just by setting the `IconCssClass` property to the [Font Awesome icon css class name](http://fortawesome.github.io/Font-Awesome/cheatsheet/) you want to be displayed in the label.

```aspx-cs
  <Rock:HighlightLabel ID="hlErrors" runat="server" LabelType="Danger" IconCssClass="fa-flag" Text="errors" />
```


# `Rock:ImageUploader`

This is a widget for selecting (simple one step uploading) and/or displaying an existing image from Rock.  It uses the [Kendo Upload](http://docs.kendoui.com/api/web/upload) technology.

```aspx-cs
    <Rock:ImageUploader ID="imgIconSmall" runat="server" Label="Small Icon Image" />
```

![Rock:ImageUploader](Attachments/UI-Toolkit/rock-imageselector-example1.png)

When the user chooses an image from their computer, it will _immediately_ upload the image and store it in the Rock BinaryFile table.  The ImageUploader's `ImageId` property will hold the Id of the `BinaryFile` entity in Rock.  To attach/relate the image to your entity, just set the `ImageId` to the appropriate property of your entity as seen in this example:

```csharp
    category.IconSmallFileId = imgIconSmall.ImageId;

    // then save as usual...
    categoryService.Save( category, CurrentPersonId );
```

Once an image has been set, it will also display a thumbnail (50x50) of the image as seen in this example:

![Rock:ImageUploader2](Attachments/UI-Toolkit/rock-imageselector-example2.png)

To display an image manually, perhaps in your `ShowEditDetails()` methods, simply set the ImageUploader's `ImageId` property to a valid file Id:

```csharp
    imgIconSmall.ImageId = category.IconSmallFileId;
    imgIconLarge.ImageId = category.IconLargeFileId;
```

If you just want to display an image in a more read only fashion, perhaps in your `ShowDetails()` method, you can use the following approach using the [GetImage.ashx feature](Files-%26-Images) in Rock:

```aspx-cs
    <asp:Literal ID="litImgHtml" runat="server" />
```

```csharp
    litImgHtml.Text = string.Format( "<img src='{0}GetImage.ashx?id={1}&width=50&height=50'/>",
        this.ResolveRockUrl( "~" ), entity.IconSmallFileId );
```


# `Rock:ModalAlert`

The ModalAlert will handle building a nice, standard Rock modal alert window that slides down when invoked with the `Show()` method.  You will probably want put this in your asp:UpdatePanel for the best effect.

```aspx-cs
    <Rock:ModalAlert ID="maWarning" runat="server" />
```

![Rock:ModalAlert](Attachments/UI-Toolkit/rock-modalalert-example.png)

When needed, you show the modal window using `Show( string, ModalAlertType )`.  You can use any of the `Rock.Web.UI.Controls.ModalAlertType` enum values including `Alert`, `Information`, `Warning`.  The modal window header/title will be appropriate to the `ModalAlertType` you specify.

```csharp
    string errorMessage = "Ouch!  That kinda hurts.";
    maWarning.Show( errorMessage, ModalAlertType.Warning );
    return;
```

> Remember: Use that same friendly, cool (but not cheeky) 'voice' in your the text for your alerts, notifications and modals.


# `Rock:ModalDialog`

This modal is useful when you really need to get the user's attention and have them supply some data or answer a question before continuing. You'll typically include some stuff inside the `<Content>...</Content>` of the Rock:ModalDialog. A Save and Cancel button will be provided on the modal, but you'll need to set up a handler for the `OnSaveClick` property.

```aspx-cs
    <Rock:ModalDialog ID="mdDialog" runat="server" Title="One More Thing..."
        OnSaveClick="mdDialog_SaveClick">
        <Content>
            <asp:ValidationSummary ID="valSummaryValue" runat="server"
              CssClass="alert alert-error" />
            <fieldset>
                <legend>Can I get your name?</legend>
                <Rock:LabeledTextBox ID="tbMdName" runat="server" Label="Full Name"
                    Placeholder="John Smith" />
            </fieldset>
        </Content>
    </Rock:ModalDialog>
```

![Rock:ModalDialog](Attachments/UI-Toolkit/s_rock-modaldialog-example.png)

Use the `Show()` method to unhide the modal and then use the `Hide()` method when finished.

```csharp
    protected void SomeWhere_mdFireButton_Click( object sender, EventArgs e )
    {
        // somewhere in your code you've handled some kind of user action
        // and now you need to show your modal dialog box...
        modalBox.Show();
    }

    protected void mdDialog_SaveClick( object sender, EventArgs e )
    {
        // Do what you need to do and then Hide if all went well.
        mdDialog.Hide();
    }
```

You can set the text of the save button using the `SaveButtonText` property.  Alternatively, if you don't provide a save click handler, the modal will render with only a single Ok button that will hide the modal when clicked.

```aspx-cs
    <Rock:ModalDialog ID="mdProperties" runat="server" Title="Properties Updated" >
        <Content>
            <!-- your content goes here -->
        </Content>
    </Rock:ModalDialog>
```

![Rock:ModalDialog](Attachments/UI-Toolkit/s_rock-modaldialog-example2.png)

Q - is it possible to prevent the Save button from being enabled if their are client side validation
errors?


# `Rock:NotificationBox`

As seen in several blocks including the CampusDetail block, the NotificationBox displays a standard notice box that the user will not miss noticing.  Valid values for the `NotificationBoxType` property are the standard Bootstrap 3 alert suffixes of "Success", "Info", "Warning" and "Danger".  Specify text for the `Heading` property which will display as a sort of 'title' for the notification box.

```aspx-cs
    <Rock:NotificationBox ID="nbEdit" runat="server" NotificationBoxType="Danger"
        Heading="Sorry..." />
    <Rock:NotificationBox ID="nbEditMode" runat="server" NotificationBoxType="Info" />
```

![Rock:NotificationBox](Attachments/UI-Toolkit/rock-notificationbox-example.png)

Set the `Text` property and Rock will do the rest.  This also comes in handy when combined with some standard messages found in the `EditModeMessage` enum:

```csharp
    if ( ! IsUserAuthorized( "Edit" ) )
    {
        nbEdit.Text = EditModeMessage.ReadOnlyEditActionNotAllowed( Campus.FriendlyTypeName );
    }

    if ( campus.IsSystem )
    {
        nbEditMode.Text = EditModeMessage.ReadOnlySystem( Campus.FriendlyTypeName );
    }
```

> Remember: Use that same friendly, cool (but not cheeky) 'voice' in your the text for your alerts, notifications and dialog windows.


# `Rock:NumberBox`

This will create a entry field that that accepts a number that must be less than the specified `MaxLength` property and fall within the `MinimumValue` and `MaximumValue` as shown here:

```aspx-cs
  <Rock:NumberBox runat="server" ID="tbCode" CssClass="input-mini"
    NumberType="Integer"
    Label="Pin" MaxLength="3" MinimumValue="0" MaximumValue="100" />
```

![Rock:NumberBox](Attachments/UI-Toolkit/rock-numberbox-example.png)

To force only whole numbers to be entered, you must specify `NumberType` with a value of `Integer`.

And because it inherits from the [Rock:RockTextBox](UI-Toolkit#rockrocktextbox) you can also use the `PrependText` and `AppendText` properties to include some text at the start and end of the field.

> TODO Put example here


# `Rock:PagePicker`

The PagePicker provides a mechanism to select an existing page.  For example, the SiteDetail block uses this to let you choose the default home page for the site being edited.  You can also use the `Required` property to require the user to set a value.  If you set the `Enabled` property to false, the picker will become read-only.

```aspx-cs
    <Rock:PagePicker ID="ppDefaultPage" runat="server" Label="Default Page"
      Required="true"/>
```

![Rock:PagePicker](Attachments/UI-Toolkit/rock-pagepicker-example.png)

Set the `Enabled` property to false to make it read-only.

Use the `SelectedValue` property to **get** the string (int) or SelectedValueAsInt()` to get the int value.  To **set** the page picker's selected page use the `SetValue( Page )` method.

```csharp
    // Get the selected page.
    site.DefaultPageId = ppDefaultPage.SelectedValueAsInt();

    // Set the pagepicker's selected page
    ppDefaultPage.SetValue( site.DefaultPage );
```


# `Rock:PersonPicker`

This is used when you need a quick, consistent way to allow the user to select a person from Rock. You can use the `Required` property to require the user to set a value.  Setting the `Enabled` property to false it will make the picker read-only.

```aspx-cs
    <Rock:PersonPicker runat="server" ID="ppGroupMember" Label="Person"
      Required="true"/>
```

![Rock:PersonPicker](Attachments/UI-Toolkit/rock-personpicker-example.png)

![Rock:PersonPicker1](Attachments/UI-Toolkit/rock-personpicker-example1.png)

![Rock:PersonPicker2](Attachments/UI-Toolkit/rock-personpicker-example2.png)

To **set** the person picker's selected person you must set the `PersonId` and `PersonName` properties or use the `SetValue( Person )` method if you have a person instance.

```csharp
    ppGroupMember.PersonId = groupMember.PersonId.ToString();
    ppGroupMember.PersonName = groupMember.Person != null ?
        groupMember.Person.FullName : None.TextHtml;

    // or use SetValue if you already have a "person" object...
    ppGroupMember.SetValue( person );
```

To **get** the selected person's id from the picker use the `PersonId` property, however please note that it's an int-string.

```csharp
    groupMember.PersonId = int.Parse( ppGroupMember.PersonId );
```

# `Rock:PersonPickerSimple`

Similar to the `Rock:PersonPicker`, this is used when you need a slightly simpler approach to picking an existing person.  It doesn't use a modal window and it's really just intended for those cases where you're just searching for and selecting a person.  You really won't be setting an initial value, just getting the one the user selects.

```aspx-cs
    <Rock:PersonPickerSimple ID="ppExistingPerson" runat="server" />
```

![Rock:PersonPickerSimple](Attachments/UI-Toolkit/rock-personpickersimple-example.png)

![Rock:PersonPickerSimple1](Attachments/UI-Toolkit/rock-personpickersimple-example1.png)


To **get** the selected person's id from the picker use the `PersonId` property, however please note that it's a nullable int.

```csharp
    int? personId = ppExistingPerson.PersonId;
    if (personId.HasValue)
    {
        // now go do something with that personId
```


# `Rock:RockCheckBox`

Generates a standard Rock checkbox with optional "help" feature (`Help` property) that slides open when the user clicks the help icon.

```aspx-cs
    <Rock:RockCheckBox ID="RockCheckBox1" runat="server" Text="Show Child Pages"
  Help="Should child pages be displayed in a menu?"/>
```

![Rock:RockCheckBox](Attachments/UI-Toolkit/rock-rockcheckbox-example.png)

```aspx-cs
    <Rock:RockCheckBox ID="RockCheckBox2" runat="server" Checked="true"
    Label="Show in Navigation"
    Help="Check the box to show in navigation controls such as TreeViews and Menus." />
```

![Rock:RockCheckBox](Attachments/UI-Toolkit/rock-rockcheckbox-example2.png)


Use the `Checked` property to get or set a value indicating whether the RockCheckBox is checked.


# `Rock:RockCheckBoxList`

This is a fairly straightforward CheckBoxList control -- except it adds the standard Rock `Help` and `Label` properties.

```aspx-cs
    <Rock:RockCheckBoxList ID="cblGroupTypes" runat="server"
        Label="Group Type(s)" DataTextField="Name" DataValueField="Id"
        Help="Lorem ipsum dolor sit amet, consectetuer adipiscing elit." />
```

![Rock:RockCheckBoxList](Attachments/UI-Toolkit/rock-labeledcheckboxlist-example2.png)

You can data-bind the RockCheckBoxList as you would any typical control.  Be sure to specify which properties you want to use for the `DataTextField` and `DataValueField` in either the markup declaration or in the code behind.

```csharp
    cblGroupTypes.DataSource = kiosk.GetLocationGroupTypes();
    cblGroupTypes.DataBind();
```

Since the `Items` property is simply a standard ListItemCollection of [ListItems](http://msdn.microsoft.com/en-us/library/system.web.ui.webcontrols.listitem.aspx) you can operate as you would with a normal CheckBoxList as shown in this example:

```csharp
    var groupTypeIds = new List<int>();
    foreach(ListItem item in cblGroupTypes.Items)
    {
        if ( item.Selected )
        {
            groupTypeIds.Add( Int32.Parse( item.Value ) );
        }
     }
```


## Regarding DataBinding Rock *Lists

The smart guys that created Rock made some things even easier for you.  Because they added a bunch of extension methods for the standard ListControl, you can now data-bind the *List type controls using these additional techniques...


### BindToEnum( Type )

Bind your list to an `enum` like this:

```csharp
    // example using the Gender enum
    aListControl.BindToEnum( typeof( Rock.Model.Gender ) );
```


### BindToDefinedType( DefinedTypeCache )

Bind your list to a [DefinedType](Defined-Types) that's in the `Rock.Web.Cache.DefinedTypeCache`:

```csharp
    // Grab the GUID for the Person Record Status DefinedType...
    var guid = new Guid( Rock.SystemGuid.DefinedType.PERSON_RECORD_STATUS);

    // Now grab it from the cache and bind a list to it...
    aListControl.BindToDefinedType( DefinedTypeCache.Read( guid ) );
```

# `Rock:RockDropDownList`

This is used to create a standard Rock drop down list.  Similar to the `DataDropDownList` and the `RockCheckBoxList` this is a fairly straightforward type of DropDownList control -- except it adds the standard Rock `Help` and `Label` properties and gives you the additional databinding capabilities described earlier.

```aspx-cs
    <Rock:RockDropDownList ID="ddlGenders" runat="server"
      Label="Genders" Help="Test for the help text" />
```

```csharp
    // Bind the drop down to the Gender options:
    aListControl.BindToEnum( typeof( Rock.Model.Gender ) );
```

![Rock:RockDropDownList](Attachments/UI-Toolkit/rock-labeleddropdownlist-example.png)

If you set the `EnhanceForLongLists` property to true, the DropDownList will enable the [Chosen plugin (by Harvest)](https://harvesthq.github.io/chosen/) search feature which makes finding things in the long drop down a breeze.

```csharp
<Rock:RockDropDownList ID="ddlRoles" runat="server" Label="Role"
  AutoPostBack="true" OnSelectedIndexChanged="ddlRoles_SelectedIndexChanged"
  EnhanceForLongLists="true" />
```

# `Rock:RockRadioButtonList`

Are you seeing a pattern yet?  This control will create a set of radio buttons. In addition to the databinding examples showed earlier with the other similar controls, here's another declarative approach which might make sense in certain situations.

```aspx-cs
    <Rock:RockRadioButtonList ID="rblUrgent" runat="server" Label="Urgent Status">
        <asp:ListItem Text="all" Value="all" Selected="True"></asp:ListItem>
        <asp:ListItem Text="only urgent" Value="urgent"></asp:ListItem>
        <asp:ListItem Text="only non-urgent" Value="non-urgent"></asp:ListItem>
    </Rock:RockRadioButtonList>
```

![Rock:RockRadioButtonList](Attachments/UI-Toolkit/rock-labeledradiobuttonlist-example.png)


# `Rock:RockLiteral`

Have you got some text or html you want to 'label'?  If so, this is the for you.

```aspx-cs
    <Rock:RockLiteral ID="litSelectedItem1" runat="server" Label="Selected Item"
        Text="<i class='icon-ok'></i> " />
    <Rock:RockLiteral ID="litStatus" runat="server" Label="Status" />
```

![Rock:RockLiteral](Attachments/UI-Toolkit/rock-labeledtext-example.png)


# `Rock:RockTextBox`

Use this control for all your standard textboxes.

```aspx-cs
    <Rock:RockTextBox ID="tbName" runat="server" Label="File Name"
      Placeholder="C:\tmp\file.txt"  />
    <Rock:RockTextBox ID="tbQuery" runat="server" Label="Query"
      TextMode="MultiLine" Rows="5" CssClass="input-xlarge" Help="Go ahead,
      don't be shy.  Put all the helpful information you can think of in
      here.  That's what it's here for.  If there is some question that the user
      may not know what to type in here than this is your online documentation tool." />
```

![Rock:RockTextBox](Attachments/UI-Toolkit/rock-labeledtextbox-example.png)

Use the `PrependText` and `AppendText` properties to put standard formatted text around your textbox:

```aspx-cs
     <Rock:RockTextBox ID="tbAppPrepend" runat="server" Label="Amount"
        PrependText="$" AppendText="<i class='icon-ok-sign'></i>" Placeholder="0.00"  />
```

![Rock:RockTextBox2](Attachments/UI-Toolkit/rock-labeledtextbox-example2.png)


# `Rock:SecurityButton`

This renders out a small image button that can be used to set security for your item.

```aspx-cs
    <Rock:SecurityButton ID="btnSecurity" runat="server"
        class="btn btn-mini pull-right" />
```

![Rock:SecurityButton](Attachments/UI-Toolkit/rock-securitybutton-example.png)

Setting the `Title` property let's you control the header title on the modal popup:

![Rock:SecurityButton2](Attachments/UI-Toolkit/s_rock-securitybutton-example2.png)

Use the `Visible` property to control whether or not to show the button:

```csharp
    btnSecurity.Visible = report.IsAuthorized( "Administrate", CurrentPerson );
```

In your block's `OnInit()` method you need to set the `EntityType` property of the security button. Later in your code, when you know what item is being edited, you can specify the actual Entity ID via the `EntityTypeId` property.

```csharp
    protected override void OnInit( EventArgs e )
    {
        // ...
        btnSecurity.EntityType = typeof( Rock.Model.Report );
    }

    // elsewhere in your code you can set the actual entity Id
    btnSecurity.EntityTypeId = report.Id;
```

# `Rock:Toggle`

This is similar to the Grid's ToggleField, but it can be used standalone in your block.

```aspx-cs
    <Rock:Toggle ID="tShowPreview" runat="server" Label="Show Preview?"
        OnText="Yes" OffText="No" Checked="true"
        Help="If set to yes, a preview will be shown immediately as you
          update your criteria." />
```

![Rock:Toggle](Attachments/UI-Toolkit/rock-labeledtoggle-example.png)

Use the `Checked` property to see if the toggle is currently 'on' or 'off'.

You can also set a handler for the `OnCheckedChanged` property if you want auto-postback handling.

```csharp
    protected void tShowPreview_CheckedChanged( object sender, EventArgs e )
    {
        var text = "You just set it to " + ( ( tShowPreview.Checked ) ? "on" : "off");
    }
```
