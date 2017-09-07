If you're using our custom check-in [Admin.ascx](https://github.com/CentralAZ/Rock-CentralAZ/blob/central-develop/RockWeb/Plugins/com_centralaz/CheckIn/Admin.ascx)[Admin.ascx.cs](https://github.com/CentralAZ/Rock-CentralAZ/blob/central-develop/RockWeb/Plugins/com_centralaz/CheckIn/Admin.ascx.cs) block you'll need to set up a "Theme" attribute on your Device entities and then use our custom [DeviceDetail.ascx](https://github.com/CentralAZ/Rock-CentralAZ/blob/central-develop/RockWeb/Plugins/com_centralaz/Core/DeviceDetail.ascx) /[DeviceDetail.ascx.cs](https://github.com/CentralAZ/Rock-CentralAZ/blob/central-develop/RockWeb/Plugins/com_centralaz/Core/DeviceDetail.ascx.cs) block to actually assign a Theme value for each of your kiosk devices.  This write-up will explain how to set these up.

## Device Attributes Page
Like the Person Attributes page under General Settings, this page will be used to add attributes to Devices.

1. Create a page under your Admin | General Settings area called "Device Attributes". 
2. Add the core Attributes block to that page.
3. Configure that block's properties
   * setting the "Configure Type" to "Yes"
   * setting the "Applies To Entity:" field to "Device".
4. Now, refresh that page then add an attribute with a key of "Theme".

# Device Detail page/block

The standard 

