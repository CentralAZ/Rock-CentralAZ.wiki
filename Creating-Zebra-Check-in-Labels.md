# Overview
Rock's check-in system uses specially formatted files to create the check-in labels. These files use the Zebra Programming Language (ZPL) to format the labels.  The instructions below will help you setup the tools you need to create check-in labels and walk you through making your first label.

# Install ZebraDesigner
ZebraDesigner is a WYSIWYG design tool for designing ZPL formated labels.  While Zebra has several different versions of the software the free ZebraDesigner has everything you'll need to make labels.  _The 'Pro' version does not have any additional features that will be needed for creating check-in labels.  It only adds capabilities like embedding RFID codes._

1. Download the [ZebraDesigner Software](http://www.zebra.com/us/en/products-services/software/design-software/zebra-designer.html#mainpartabscontainer_71ac=downloads).
2. Run the setup selecting all of the defaults.
3. Launch the application. The first time it is run it will ask you to install a ZDesigner print driver.  Select the 'Add Printer' button to add this driver.
    1. Walk-thru the wizard steps until you reach the Select Printer screen.  Here, select the printer model you'll be working with.  We use the GX 420d.
    2. Next you will need to pick a port where the printer is attached.  While it's easier to select a print connected through USB, connecting to one via IP would allow it to also be used from Rock.  To connect it via IP first get the the IP address of the printer (press and hold the feed button until it flashes once then release.  A network configuration label should be printed that lists the printers IP.) Next press the "Add Port..." button and type in the IP address in both the "Port Name" and "IP Address field". Finally, press OK. Select this new port and click "Next". 
4. Ensure that the "Launch installation of Zebra Font Downloader Setup Wizard" is checked and click "Next".
5. Walk through the setup wizard.
6. The ZebraDesigner is now installed.  You should now be able to open the program, select a default label and print it to the printer you configured.
