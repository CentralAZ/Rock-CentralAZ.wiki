
**********************************************
**NOTICE** :bangbang:

:clock10: THIS DOCUMENT IS SCHEDULED FOR DELETION. 

You can find this material in the [Naming Conventions](http://www.rockrms.com/Rock/BookContent/16/16#namingconventions) section of the [101 Launchpad book](http://www.rockrms.com/Rock/BookContent/16/16#namingconventions).
**********************************************

Besides what was covered in the [[Coding Standards]] section, when you write custom stuff please adhere to the rules below to avoid collisions with other developer's stuff.  We've decided to standardize on using your church or organizations's domain name as the main naming prefix.

## Quick Reference

    Component/Item         | Rule                                            | Example
    ---------------------- | ----------------------------------------------- | -------------------
    Tables            | `_<reversed_domain>_<project>_<tablename>`    | `_com_mychurch_MyProjectName_Book`
    Stored Procedures | `_<reversed_domain>_sp<project and/or component>` | `_com_mychurch_spWidgetGet`
    User Functions    | `_<reversed_domain>_unf<project and/or component>` | `_com_mychurch_unfWidgetCalc`
    Class Namespace   | `<reversed.domain>.<project>`     | `com.mychurch.MyProjectName`
    Block Namespace   | `RockWeb.Plugins.<reversed_domain>.<project>`  | `RockWeb.Plugins.com_mychurch.MyProjectName`
    Assemblies        | `<reversed.domain>.<project>.dll` | `com.mychurch.MyProjectName.dll`
    Block Location    | `RockWeb/Plugins/<reversed_domain>/<project>/` | `RockWeb/Plugins/com_mychurch/MyProject/`
    API path          | `api/<reversed.domain>/`   | `api/com.mychurch/`
    Global Attributes | `com.mychurch.<variable>` | `com.mychurch.AmazingWidgetFoo`
    Private Class Property  | `_<property>` | `_fooId`
    Querystring Parameters | use field/property case (Pascal Case)  | `GroupId`
 
*Note that for Blocks, the Reversed Domain uses an Underscore instead of a Dot. This is intentional to help prevent namespace resolution conflicts.


# Custom Tables

Custom tables should be **prefixed with an underscore** followed by your reversed, lowercase domain name, then your ProjectName  --replacing all dots with underscores.


# Custom Namespaces, Classes, & Assemblies

Prefix your namespaces/classes & assemblies with your reversed, lowercase domain name, then your ProjectName

```csharp
namespace com.mychurch.MyProjectName
{
    public class Book
    {
        public int Id { get; set; }
        // ...
```

Private class properties should be **prefixed with an underscore** as illustrated here.

```csharp
   #region Fields

   private int? _fooId;
   private Note _note;

   #endregion
```


# Custom Block Location

Put custom blocks into the Plugins folder into a sub-folder named after your organization's domain name in 
the format `RockWeb/Plugins/<reversed_domain>/<project>/`.  In the case of Blocks, your reversed domain should use an underscore instead of a dot.

```
RockWeb
\---Plugins
    \---com_mychurch
        +---MyProject
        |   |   Widget.ascx
        |   |
        |   +---Assets
        |   +---Scripts
        |   |       widget.js
        |   |
        |   \---Styles
        |           widget.css
        |
        +---Scripts
        \---Styles
                myshared.css
```



# Custom API

When developing custom API extensions, developers must use a folder convention `api/<com.domain>/` (such as `api/com.ccvonline/`) to avoid collisions with other custom developer APIs.

# Standard Control Variable Naming 

When you're using a control in your block or other code, name them with the prefixes noted here:

               Control Type              | Prefix         | Example                      
               ------------------------- | -------------- | ---------------------------- 
               AccountPicker             | `acctp`        |     
               AutoCompleteDropDown      | `ac`           | acPersonSelect                         
               AttributeEditor           | `edt`          | edtGroupMemberAttributes     
               Badge                     | `badge`        | badgeNotice                  
               BinaryFilePicker          | `bfp`          |                              
               BinaryFileTypePicker      | `bftp`         |                              
               BirthdayPicker            | `bdayp`        |                              
               **BootstrapButton**           | `bbtn`         | bbtnSearch                   
               **Button**                    | `btn`          | btnSendLogin                 
               ButtonDropDownList        | `bddl`         |                              
               CampusesPicker            | `mcamp`        |                              
               CampusPicker              | `camp`         |                              
               CategoryPicker            | `catp`         | catpCategory                 
               CheckBox                  | `cb`           | cbUnlisted                   
               CheckBoxList              | `cbl`          |                              
               CodeEditor                | `ce`           |                              
               CompareValidator          | `coval`        |                              
               ComponentPicker           | `comp`         |                              
               ConfirmPageUnload         | `conpu`        |                              
               CustomValidator           | `cval`         |                              
               **DataDropDownList**          | `ddl`          | ddlDataView                  
               DataPager                 | `dpgr`         |                              
               DataTextBox               | `dtb`          | dtbDescription               
               DatePicker                | `dp`           | dpAnniversaryDate            
               DateRangePicker           | `drp`          |                              
               DateTimePicker            | `dtp`          | dtpFutureSendAt              
               DropDownList              | `ddl`          |                              
               EntityTypePicker          | `etp`          |                              
               FieldTypeList             | `ftl`          |                              
               FileUpload                | `fup`          |                              
               FileUploader              | `fupr`         |                              
               GeoPicker                 | `geop`         |                              
               **Grid**                      | `g`            | gMembers                     
               **GridFilter**                | `gf`           | gfSettings                   
               GroupPicker               | `gp`           |                              
               GroupRolePicker           | `grp`          |                              
               GroupTypePicker           | `gtp`          |                              
               HelpBlock                 | `hb`           |                              
               **HiddenField**               | `hf`           | hfValue                      
               **HighlightLabel**            | `hlbl`         | hlblUrgent                   
               HtmlEditor                | `html`         |                              
               HyperLink                 | `hl`           |                              
               Image                     | `img`          |                              
               ImageButton               | `imb`          |                              
               ImageUploader             | `imgup`        | imgupPhoto                   
               **Label**                     | `lbl`          | lblApprovedByPerson          
               **LinkButton**                | `lb`           | lbLoginLogout                
               ListView                  | `lv`           |                              
               **Literal**                   | `l`            | lPostText                    
               LocationItemPicker        | `locip`        |                              
               LocationPicker            | `locp`         |                              
               MergeFieldPicker          | `mfp`          |                              
               **ModalAlert**                | `ma`           | maDeleteWarning              
               ModalDialog               | `md`           | mdPreview                    
               ModalPopupExtender        | `mpe`          |                              
               MonthDayPicker            | `mdp`          |                              
               MonthYearPicker           | `myp`          |                              
               NewFamilyMembers          | `nfm`          | nfmMembers                   
               NoteContainer             | `note`         | noteComments                 
               **NotificationBox**           | `nb`           | nbError                      
               NumberBox                 | `numb`         |                              
               NumberRangeEditor         | `nre`          |                              
               PagePicker                | `pagep`        | pagepRedirectTo              
               **Panel**                     | `pnl`          | pnlValue                     
               PanelWidget               | `pnlw`         | pnlwDisplay                  
               PersonPicker              | `pp`           | ppGroupMemberPerson          
               PersonProfileBadgeList    | `badgel`       |                              
               PlaceHolder               | `ph`           | phSuccess                    
               PostBackTrigger           | `trgr`         |                              
               RadioButtonList           | `rbl`          |                              
               **Repeater**                  | `rpt`          | rptCompletedPledges          
               RockBulletedList          | `blst`         |                              
               **RockCheckBox**              | `cb`           | cbValue                      
               RockCheckBoxList          | `cbl`          |                              
               RockControlWrapper        | `wrap`         |                              
               **RockDropDownList**          | `ddl`          | ddlGender                    
               RockLiteral               | `l`            |                              
               **RockRadioButtonList**       | `rbl`          | rblStatus                    
               **RockTextBox**               | `tb`           | tbEmail                      
               ScheduleBuilder           | `schedb`       |                              
               SecurityButton            | `sbtn`         |                              
               StateDropDownList         | `statep`       |                              
               Table                     | `tbl`          |                              
               TagList                   | `tagl`         |                              
               TermDescription           | `termd`        | termdTransactionCode         
               TextBox                   | `tb`           | tbNewNote                    
               TimePicker                | `timep`        | timepStartTime               
               Toggle                    | `tgl`          |                              
               **UpdatePanel**               | `upnl`         | upnlSettings                 
               ValidationSummary         | `val`          | valSummaryTop               
               Xml                       | `xml`          | xmlContent                   

> Bold items are the most frequently used controls.

# Standard Field/Property Naming

If you really want to make the core team happy, you can follow these naming conventions on your entity property/fields:

    Data              | Field Name Convention | SQL Datatype   | C# Datatype  | Note
    -----------       | --------------------- | -------------- | ------------ | ----
    Name              | Name                  | nvarchar(100)  | string       | Grids, Unique, Not Null, Not Empty
    Description       | Description           | nvarchar(max)  | string       | NoGrid, NotUnique, Optional
    Date/Time         | ..DateTime            | DateTime       | DateTime     | 
    Date              | ..Date                | DateTime       | DateTime     | 
    Time              | ..Time                | DateTime       | DateTime     | 
    Url               | ..Url                 | nvarchar(2000) | string       | http://stackoverflow.com/questions/417142/what-is-the-maximum-length-of-a-url
    Birthdate - Month | BirthMonth            | int            | int          | 
    Birthdate - Day   | BirthDay              | int            | int          | 
    Birthdate - Year  | BirthYear             | int            | int          | optional, null means not disclosed
    email             | ..Email               | nvarchar(254)  | string       | http://stackoverflow.com/questions/386294/maximum-length-of-a-valid-email-address
    boolean           | Is.. (unless obvious) | bit            | bool         | 0 = false, 1 = true (try to avoid double negatives, for example "NotEnabled")
    First,Middle,Last name | ..Name           | nvarchar(50)   | string       | 
    FullName          | ..FullName            | nvarchar(152)  |              | 
    Guid              | Guid                  | uniqueidentifier | Guid       | Unique, Not Displayed, Not Null, Not Empty, Required Column for Rock Tables
    Duration          | ..Duration            | int            | int          | a field that implies a number of seconds or minutes of something
    Path/FileName     | ..Path/Filename       | nvarchar(260)  | string       | http://msdn.microsoft.com/en-us/library/aa365247.aspx
    Order             | ..Order               | int            | int          | 
    Currency          | ..Amount              | decimal (18,2) | decimal      | US Dollar Only
    Percent           |                       |                |              | TBD 100%, 1 or 100.  100 reads better
    Password          | Password              | nvarchar(128)  | string       | 
    Html              | ..Html                | nvarchar(max)  | string       | 
    PhoneNumber       | PhoneNumber           | nvarchar(20)   | string       | store unformatted, no spaces, no dashes, no parentheses
    PhoneNumberExtension | [PhoneNumber]Extension | nvarchar(20) | string     | store unformatted, no spaces, no dashes, no parentheses
    PrimaryKey        | Id                    | int            | int          | 
    ForeignKey        | `[optional]`+`<ParentTableName>`+Id | int | int       | ex. see Note's NoteTypeId
    DefinedValue Foreign Key | `<DefinedType.Name>`+ValueId |  |              | a ref to a DefinedValue of a DefinedType
    BinaryFile Foreign Key   | `[optional]`+FileId          |  |              | ex. Page's IconFileId


# Utility Class Naming Conventions

    Class Name Convention | Description                                 | Example
    --------------------- | --------------------------------------------|----------------
    `..Picker`            |  users selecting and picking an item        | CampusPicker
    `..Uploader`          |  editor control for selecting or uploading  | ImageUploader
    `..List`              |  used for simple list/grid-like controls    | ButtonDropDownList