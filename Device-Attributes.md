## Introduction

If you're using our custom check-in [Admin.ascx](https://github.com/CentralAZ/Rock-CentralAZ/blob/central-develop/RockWeb/Plugins/com_centralaz/CheckIn/Admin.ascx)[Admin.ascx.cs](https://github.com/CentralAZ/Rock-CentralAZ/blob/central-develop/RockWeb/Plugins/com_centralaz/CheckIn/Admin.ascx.cs) block you'll need to set up a "Theme" attribute on your Device entities and then use our custom [DeviceDetail.ascx](https://github.com/CentralAZ/Rock-CentralAZ/blob/central-develop/RockWeb/Plugins/com_centralaz/Core/DeviceDetail.ascx) /[DeviceDetail.ascx.cs](https://github.com/CentralAZ/Rock-CentralAZ/blob/central-develop/RockWeb/Plugins/com_centralaz/Core/DeviceDetail.ascx.cs) block to actually assign a Theme value for each of your kiosk devices.  This write-up will explain how to set these up.

## Device Attributes Page
Like the Person Attributes page under General Settings, this page will be used to add attributes to Devices.

1. Create a page under your Admin | General Settings area called "Device Attributes". 
2. Add the core Attributes block to that page.
3. Configure that block's properties
   * setting the "Configure Type" to "Yes"
   * setting the "Applies To Entity:" field to "Device".
4. Now, refresh that page then add an attribute with a key of "Theme".

## Device Detail page/block
The standard device detail page does not have any code that allows you to set device attribute values,  however our custom block does.  

_At some point in the future, the standard core block might have this feature so you may want to avoid disturbing your device details page._  That's why we recommend just setting up a custom Device Details page and then re-configure your Device list page to use your new custom page.

1. Download our custom Device Detail block (both the .ascx and .ascx.cs) and put it under the `Plugins/com_centralaz/Core/` folder.
1. Go to your **Devices** list page and add a child page called "Device Detail (Custom)".
2. Go to this new page and add the custom `com_centralaz > Core` Device Detail block to that page:
[![Adding the custom Device Detail block](https://preview.ibb.co/iJ7Sya/Custom_Device_Detail.png)](https://ibb.co/du30J)
3. Lastly, go to your back to your **Devices** list page and change the block's "Details Page" setting to your custom "Device Detail (Custom)" page.

Once you do this, clicking on a device in the list should take you to the new details page where you can set your kiosk device to have a Theme.



