**********************************************
**NOTICE**!

THIS DOCUMENT IS SCHEDULED FOR DELETION. 

This material will be included in a Rock guide called Creating Themes.

In the mean time be sure to read the [section on Layouts](http://www.rockrms.com/Rock/BookContent/14/14#lookingdeeperatlayouts) in the Designing and Building Websites Using Rock and this [Rock Themes video](http://www.rockrms.com/page/513?Item=85) recorded at the 2014 CITRT.

**********************************************

## Standard Conventions for Naming Layouts

A theme should have these which has eight standard layouts (Blank, Dialog, Error, FullWidth, Homepage, LeftSidebar, RightSidebar, and ThreeColumn) as shown below.

* Blank
* Dialog
* Error
* FullWidth
* Homepage
* LeftSidebar
* RightSidebar
* ThreeColumn

## Standard Conventions for Naming Zones in your Layouts

To make life easier for Rock administrators everywhere, use these same Zone names in your layouts.  This will make it a breeze to change from one theme to another.

* Header
* Navigation
* Feature
* SubFeature
* Main
* Section A
* Section B
* Section C
* Section D
* Sidebar 1
* Sidebar 2
* Footer
* Sidebar
* Login

![External Theme Layouts](Attachments/Creating-a-Theme/external-theme-layouts.png)


## Standard Folder Structure

The recommended folder structure for any custom themes you create should be similar to the default **Stark** theme.

```
\---Themes
    \---Stark
        +---Assets
        |   +---Fonts
        |   |       OpenSans-Regular-webfont.eot
        |   |       OpenSans-Regular-webfont.svg
        |   |       ...etc...
        |   |
        |   +---Images
        |   |       header-texture.png
        |   |       light-texture.png
        |   |
        |   +---Liquid
        |   |       _PageNav.liquid
        |   |
        |   +---Scripts
        |           your-theme-library.js
        |    
        +---Layouts
        |       Dialog.aspx
        |       Dialog.master
        |       Error.aspx
        |       Error.aspx.cs
        |       FullWidth.aspx
        |       Homepage.aspx
        |       LeftSidebar.aspx
        |       RightSidebar.aspx
        |       Site.Master
        |       ThreeColumn.aspx
        |
        +---Styles
                _variables.less
                bootstrap.css
                boostrap.less
                theme.css
                theme.less
```

We recommend an `Assets` folder be used to store any fonts, icons, images, and scripts your theme uses. Likewise, the Styles folders would be used to store your theme's stylesheets.