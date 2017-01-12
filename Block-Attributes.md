As described in the [Block Attributes](Blocks#block-attributes) section of the [[Blocks]] page, you can add these to your Blocks to make them flexible, generic and configurable.

For example, if you add this to your block:

```c#
    using Rock.Attribute;

    [IntegerField( "Cache Duration", "Number of seconds to cache the content.", false, 0 )]
    public partial class HtmlContent : RockBlock
    {
        // ...
```

Rock will create the UI (in the Block Properties found under the Block Configuration toolbar) that allows people with the 'Administrate' role-action to set the value.

![Rock creates the UI to allow people with the 'Administrate' role-action to set block attribute values](Attachments/Blocks/s_BlockProperties.png)

Use the `GetAttributeValue( attributeName )` method to get an attribute's value. 

```c#
    int duration = Convert.ToInt32( GetAttributeValue( "CacheDuration") );
```

## Properties

Each attribute field type will generally have a name, description, default value, a 'required' boolean, category, and order, but some types will have additional properties you can control.  You can provide these as named arguments which may make it a bit easier to read in your code.  Here are the parameters that are common to all field attribute types:

* **name** - (string) This is the _title_ of the field which is shown to the administrator user.  This is different than the programmatic key you use when you call `GetAttributeValue( string )` described earlier. If you don't specify a key argument, by convention, the name (stripped of all spaces) is used as the key.
* **description** - (string) This is the text that is shown in the help bubble. 
* **required** - (boolean) Indicates whether or not a value must be provided/configured.
* **defaultValue** - (mixed) Holds a default value which is appropriate for the field type.
* **category** - (string) Used to group field attribute types into logical sets.  This is useful when you have many fields which are related.
* **order** - (int) Used to order the field attribute types.  The order is used first to determine the ordering for the category groupings and then it's used to order fields within the group.  As such, you may wish to adopt the "tens" strategy whereby your first field category group uses the orders 10, 11, 12, etc. and your next field category uses 20, 21, etc. 
* **key** - (string) As mentioned earlier, the key is used to access the stored values for the attributes via the `GetAttributeValue( string )` method.

![ ](Attachments/Blocks/s_BlockProperties-explained.png)

Please use a span tag with css class "tip tip-lava" or "tip tip-html" in your block's Description (help) field if your block value supports HTML or Lava syntax.

```html
    <span class='tip tip-lava'></span> <span class='tip tip-html'></span>
```

> Tip: If you set your block property to have a category of "Advanced" it will place it on the
Advanced Settings tab.  We recommend you move your 20% (you know, the 80-20 rule?) over there
to keep the typical settings simplified and less cluttered.

> NOTE: There is a different kind of configurable property, called [[Global Attributes]], which are not block _instance_ specific but instead are used to store configurable, system-wide values that can be shared and used anywhere in Rock.  See the [[Global Attributes]] section for more information about these settings.

## Types of Block Attributes

The following are the types of attributes you can use on your block.

* [AccountField](Block-Attributes#accountfield)
* [AccountsField](Block-Attributes#accountsfield)
* [AttributeCategoryField](Block-Attributes#attributecategoryfield)
* [BinaryFileTypeField](Block-Attributes#binaryfiletypefield)
* [BooleanField](Block-Attributes#booleanfield)
* [CampusField](Block-Attributes#campusfield)
* [CampusesField](Block-Attributes#campusesfield)
* [CategoryField](Block-Attributes#categoryfield)
* [ComponentField](Block-Attributes#componentfield)
* [ComponentsField](Block-Attributes#componentsfield)
* [CustomCheckboxListField](Block-Attributes#customcheckboxlistfield)
* [CustomDropdownListField](Block-Attributes#customdropdownlistfield)
* [CustomRadioListField](Block-Attributes#customradiolistfield)
* [DateField](Block-Attributes#datefield)
* [DateRangeField](Block-Attributes#daterangefield)
* [DecimalField](Block-Attributes#decimalfield)
* [DecimalRangeField](Block-Attributes#decimalrangefield)
* [DefinedValueField](Block-Attributes#definedvaluefield)
* [EmailTemplateField](Block-Attributes#emailtemplatefield)
* [EntityTypeField](Block-Attributes#entitytypefield)
* [Field](Block-Attributes#field)
* [GroupField](Block-Attributes#groupfield)
* [GroupRoleField](Block-Attributes#grouprolefield)
* [GroupTypeField](Block-Attributes#grouptypefield)
* [GroupTypesField](Block-Attributes#grouptypesfield)
* [IntegerField](Block-Attributes#integerfield)
* [IntegerRangeField](Block-Attributes#integerrangefield)
* [LinkedPage](Block-Attributes#linkedpage)
* [LocationField](Block-Attributes#locationfield)
* [MemoField](Block-Attributes#memofield)
* [TextField](Block-Attributes#textfield)
* [WorkflowTypeField](Block-Attributes#workflowtypefield)

> NOTE: This section below is meant for reference.  You can quickly scan through it to familiarize yourself with all the different kinds of block attributes and refer back to it later.

### AccountField

AccountField creates an FinancialAccount picker which allows only a single item to be selected.

```csharp
    [AccountField( "Account", "The account that new pledges will be allocated toward", true, "", "", 0, "DefaultAccount" )]
```

![ ](Attachments/Blocks/FieldAttributes/accountfield-example.png)

You can get the selected account's guid like this:

```csharp
   var accountGuid = GetAttributeValue( "DefaultAccount" );
```

### AccountsField

AccountsField is similar to the previous except it allows _multiple accounts_ to be selected and saved.  You will access the stored values slightly differently when using this attribute field type.

```csharp
    [AccountsField( "Accounts", "The accounts that new pledges will be allocated toward", true, "", "", 0, "DefaultAccounts" )]
```

![ ](Attachments/Blocks/FieldAttributes/accountsfield-example.png)

You can get all the guids (strings) of the selected accounts using the `GetAttributeValues()` method like this:

```csharp
   List<string> accountGuids = GetAttributeValues( "DefaultAccount" );

  // or if you prefer a list of Guids use this:
   List<Guid> accountGuids = GetAttributeValues( "DefaultAccounts" ).Select( Guid.Parse ).ToList();
```

### AttributeCategoryField

> TODO: This section needs some actual content.

### BinaryFileTypeField

> TODO: This section needs some actual content.

### BooleanField

The BooleanField will render a checkbox.

Example 1 - a simple checkbox.

```csharp
    [BooleanField( "Show Notification" )]
```

![ ](Attachments/Blocks/FieldAttributes/boolean-example.png)

Example 2 - This will render a checkbox, which defaults to true (checked), within a grouping category called "Applies To" and with a helpful description.

```csharp
    [BooleanField( "Global Tags", "Edit global tags (vs. personal tags)?", true,
      "Applies To" )]
```

![ ](Attachments/Blocks/FieldAttributes/boolean-example2b.png)

Example 3 - This next example shows another feature of the BooleanField: true and false text. In this case, immediately following the key ("Grade") you can supply some text that represents when the boolean is `true` followed by the text that represents the `false` boolean value. 

```csharp
    [BooleanField( "Grade", "Require a grade for each child", "Don't require", "Should Grade be required for each child added?", false, "", 3 )]
```

> TODO: Find example that shows this in action
![ ](Attachments/Blocks/FieldAttributes/boolean-example3.png)

To get the value of the boolean use the `GetAttributeValue( string key )` passing in the attribute's "key".  Unless you specifically defined a key, it will be the name of your attribute with the spaces removed.

```csharp
   // using extension method to get the boolean value
   bool useGlobalTags = GetAttributeValue( "Global Tags" ).FromTrueFalse();

   // using standard ToBoolean conversion
   bool showNotifications = Convert.ToBoolean( GetAttributeValue( "ShowNotification" ) );
```

> NOTE: We've created some useful [[Extensions Methods]], like the FromTrueFalse() shown above.

### CampusField

> TODO: This section needs some actual content.

### CampusesField

Renders a set of checkboxes of each campus allowing for multiple selection.

Example 1 - This will render the campus checkboxes with the required value set to false allowing the administrator to select/check none of them if desired.

```csharp
    [CampusesField( "Campuses", "Display Ads for selected campus" )]
```

![ ](Attachments/Blocks/FieldAttributes/campuses-example.png)

### CategoryField

> TODO: This section needs some actual content.

### ComponentField

> TODO: This section needs some actual content.

### ComponentsField

> TODO: This section needs some actual content.

### CustomCheckboxListField

This field type lets you define a custom list of values from which the administrator can pick.  It will render the list as a group of checkboxes allowing one or more items to be selected.

The format of the `listSource` (values) field is a comma delimited set of [value]s or [value]:[text] pairs or a SQL Select statement that returns result set with a `Value` and `Text` column.  The [text] part will be shown to the user while the value will be used internally and stored/saved.  In the `defaultValue` parameter you can default select one or more items by using a comma delimited set of [value]s as shown below.   

Example 1 - an _Audience to Target_ option will be shown with two checkboxes, "Primary" and a "Secondary", and by default they will both be selected/checked.
 
```csharp
   [CustomCheckboxListField( "Audience to Target", "The audience to display marketing items for.",
       "1:Primary,2:Secondary", false, "1,2" )]
```

![ ](Attachments/Blocks/FieldAttributes/customcheckboxlist-example.png)

In order to make things clearer to you and other developers, you can also use named parameters as shown here with the `required` and `defaultValue` parameters:
 
```csharp
   [CustomCheckboxListField( "Audience to Target", "The audience to display marketing items for.",
       "1:Primary,2:Secondary", required: false, defaultValue:"1,2" )]
```

### CustomDropdownListField

Similar to the previous field, this field type lets you define a custom list of values from which the administrator can pick.  It will render the list as a dropdown list allowing an item to be selected.

The format of the `listSource` (values) field is a comma delimited set of [value]s or [value]:[text] pairs or a SQL Select statement that returns result set with a `Value` and `Text` column.  The [text] part will be shown to the user while the value will be used internally and stored/saved.  In the `defaultValue` parameter you can default select and item by providing the value as shown below. 

```csharp
    [CustomDropdownListField( "Start Time", "the time at which the notice will be processed",
        "1:6 AM,2:7 AM,3:8 AM", false, "2" )]
```

![ ](Attachments/Blocks/FieldAttributes/customdropdownlist-example.png)

Example 2 - Using a SQL select statement for the `listSource`. 

```csharp
    [CustomDropdownListField( "Primary Role", "the main role for this request",
        listSource:"SELECT [Id] as 'Value', [Name] as 'Text' FROM [GroupRole] ORDER BY [SortOrder]")]
```

![ ](Attachments/Blocks/FieldAttributes/customdropdownlist-example2.png)

### CustomRadioListField

Similar to the Custom Checkbox and Dropdown attribute fields, this field type lets you define a custom list of values from which the administrator can select one.  It will render the list as a radio button group allowing a single item to be selected.

The format of the `listSource` (values) field is a comma delimited set of [value]s or [value]:[text] pairs or a SQL Select statement that returns result set with a `Value` and `Text` column.  The [text] part will be shown to the user while the value will be used internally and stored/saved.  In the `defaultValue` parameter you can default select and item by providing the value as shown below. 

Example 1 - A static list of radio buttons for Yes and No that defaults to No and is required.

```csharp
    [CustomRadioListField( "Radio Options", "a list of options", "1:Yes,2:No", required: true,
        defaultValue: "2" )]
```

![ ](Attachments/Blocks/FieldAttributes/customradiolistfield-example.png)

Example 2 - Using a SQL select statement for the `listSource` to get a list of Rock Campuses. 

```csharp
    [CustomRadioListField( "Choose Campus", "a list of campuses",
        listSource: "SELECT [Id] as 'Value', [Name] as 'Text' FROM [Campus] ORDER BY [Name]" )]
```

![ ](Attachments/Blocks/FieldAttributes/customradiolistfield-example2.png)

### DateField

This will create a calendar date picker for quickly selecting a particular date.

```csharp
    [DateField( "Start Date", "The beginning date for the range.", key: "DefaultStartDate" )]
```

![ ](Attachments/Blocks/FieldAttributes/datefield-example.png)

```csharp
    // Get the admin configured value
    var start = GetAttributeValue( "DefaultStartDate" );
```

### DateRangeField

> TODO: This section needs some actual content.

### DecimalField

> TODO: This section needs some actual content.

### DecimalRangeField

> TODO: This section needs some actual content.

### DefinedValueField

This field will build a drop down selector listing all the values for the given [DefinedType](Defined-Types).  Whether your in need of a well known value or a custom value from a custom DefinedType you added into the system, this attribute field simplifies getting & setting the administrator configured value.

```csharp
    [DefinedValueField( Rock.SystemGuid.DefinedType.MARKETING_CAMPAIGN_AUDIENCE_TYPE, "Audience",
        "The audience you wish to target with ads." )]
```

![ ](Attachments/Blocks/FieldAttributes/definedvaluefield-example.png)


### EmailTemplateField

> TODO: This section needs some actual content.

### EncryptedTextField

This store the block setting's configured value encrypted.  Your code will need to decrypt the value before using.

```csharp
    [EncryptedTextField( "Password", "Special Password", true, "", "", 1, null, true )]
```

You should decrypt before attempting to use the value in your code:

```csharp
   var password = Encryption.DecryptString( GetAttributeValue( "Password" ) );
```


### EntityTypeField

This will render a drop down list of all known Rock [Entities](Entities-(General)).  It's useful if your block has some general purpose functionality which can be applied to specific entities.

```csharp
    [EntityType( "Selected Type", "Select the entity type you wish to bind to the tree view." )]
```

![ ](Attachments/Blocks/FieldAttributes/entitytypefield-example.png)


### GroupField

Renders a flat list of all groups in the form of a dropdown list.

```csharp
    [GroupField( "Group", "Select the root group to show in this block." )]
```

### GroupRoleField

> TODO: This section needs some actual content.

### GroupTypeField

> TODO: This section needs some actual content.

### GroupTypesField

Renders all known group types in the form of a set of checkboxes.

```csharp
    [GroupTypesField( "Group Types", "Select group types to show in this block." )]
```

![ ](Attachments/Blocks/FieldAttributes/grouptypesfield-example.png)

### IntegerField

An integer field renders as a textbox that accepts only whole number (integer) values as input.

Example 1 - An empty field that accepts a whole number but does not require a setting.

```csharp
    [IntegerField( "Max Items", "Maximum number of items to display; otherwise shows all." )]
```

![ ](Attachments/Blocks/FieldAttributes/integerfield-example.png)

Example 2 - Defaults to the value of 0 and requires a number to be set.

```csharp
    [IntegerField( "Cache Duration", "Number of seconds to cache the content.",
        required: true, defaultValue: 60)]
```

![ ](Attachments/Blocks/FieldAttributes/integerfield-example2.png)

### IntegerRangeField

> TODO: This section needs some actual content.


### LinkedPage

This attribute renders dropdown list of pages. It lets the administrator wire up pages to your block that may be unknown to you (the developer) and is handy when your block has a relationship to something but does not handle the functionality for that thing.

```csharp
    [LinkedPage( "Calendar Page", "The page that holds the calendar for viewing upcoming events." )]
```

![ ](Attachments/Blocks/FieldAttributes/detailpagefield-example.png)

If you need to navigate to that page, you can do so with the `NavigateToLinkedPage()` method:

```csharp
    NavigateToLinkedPage( "CalendarPage", queryParams )
```


### LocationField

> TODO: This section needs some actual content.


### MemoField

The MemoField is basically a textarea; useful in those cases when you need several lines to show on screen.

```csharp
    [MemoField( "Success Header", "The text (HTML) to display at the top of the confirmation section?", true, @"
<p>
Thank-you for your generous contribution.  Your support is helping {{ OrganizationName }} actively 
achieve our mission.  We are very grateful for your commitment. 
</p>
", "Text Options", 15 )]
```

![ ](Attachments/Blocks/FieldAttributes/memofield-example.png)


### TextField

Renders a simple textbox useful for collecting a miscellaneous value from the administrator.

Example 1 - a textbox with no default and requiring no value.

```csharp
    [TextField( "License Key", "The Service Objects License Key" )]
```

![ ](Attachments/Blocks/FieldAttributes/textboxfield-example.png)

Example 1 - a textbox with a default and also requires a value.

```csharp
    [TextField( "XSLT File", "The path to the XSLT File ", required: true,
        defaultValue: "~/Assets/XSLT/PageList.xslt" )]
```

![ ](Attachments/Blocks/FieldAttributes/textboxfield-example2.png)


### WorkflowTypeField

Renders field for selecting a single defined workflow.

```csharp
     [WorkflowTypeField("Workflow", "An optional workflow to activate for any new file uploaded")]
```

![ ](Attachments/Blocks/FieldAttributes/workflowtypefield-example.png)

## Your Own Custom Field Attributes

> Note: Creating custom field attributes is considered an advanced topic.

By extending `Rock.Attribute.FieldAttribute`, custom field types can be created (that exist in other assemblies) and utilized in block properties.  See the [[Custom Field Attributes and FieldTypes]] for the details.

## Saving Attribute Values

Although it's a pretty rare need, sometimes you may be in a situation where your block is capturing some data and needs to store it in the block attribute value.  In these cases, after setting all your values using the `SetAttributeValue( string key, string value )` method, you will need to call the `SaveAttributeValues( int? personId )` as seen in this example:

```csharp
    SetAttributeValue( "XsltFilePath", tbXslt.Text );
    SetAttributeValue( "PersonReport", cbPersonReport.Checked.ToString());
    SetAttributeValue( "ShowColumns", ddlHideShow.SelectedValue );
    SaveAttributeValues( CurrentPersonId );
```