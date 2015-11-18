### Custom Labels

For our legacy labels that create nametags, claim-tickets and attendance labels, we use the following technique to load the custom assembly during the Success stage of check-in.

A ZPL file (.prn) is preloaded into Rock and the first line of the file is the string `Assembly:<assemblyName>,<assesmblyClass>` (where assemblyName is the name of the assembly and assemblyClass is class name that handles the printing).  The remaining lines specify merge fields and are surrounded with `^FD` and `^FS` fields.

**Example .prn file:**
```
Assembly:com.centralaz.CheckInLabels,ChildrensLabelProvider
^FDCentralAZ.AttendanceLabelTitle^FS
^FDCentralAZ.BirthdayImageFile^FS
^FDCentralAZ.ClaimCardTitle^FS
^FDCentralAZ.ClaimCardFooter^FS
^FDCentralAZ.HealthNotesTitle^FS
^FDCentralAZ.LogoImageFile^FS
^FDCentralAZ.ParentsInitialsTitle^FS
^FDCentralAZ.ServicesLabel^FS
```