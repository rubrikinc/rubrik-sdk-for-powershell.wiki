# How To: Use vSphere Tags to Protect VMs

VMware uses the concept of Tags to provide metadata about objects found in a vSphere environment. Tags are organized inside of Categories, which provide a hierarchy to administrators to help label and identify portions of the vSphere stack. Tags can also be used to express the Rubrik SLA Domain required for a virtual machine. Using PowerShell, an administrator has the power to sync (pull) SLA Domains into vSphere to create new tags, or protect (push) tag data into Rubrik to associate a virtual machine with an SLA Domain.

***

## Sync (Pull) Tags

If desired, you can use the `Sync-RubrikTag` cmdlet to request all of the SLA Domain information from Rubrik and translate them into vSphere tags. The parameter `-Category` is used to specify the name of the Category to either create (if missing) or use (if it exists) to build tags within.

Example: `Sync-RubrikTag -Category 'Rubrik'`

This will create a tag for each SLA Domain inside of the category named `Rubrik`.

You can also use existing tags and map how they relate to SLA Domains using the cmdlet below.

## Protect (Push) Rubrik SLA Domain Tags

If you've sync'ed tags from Rubrik to vSphere, an administrator can begin assigning them to virtual machines to express the SLA Domain desired for one or more servers. Then, to protect these virtual machines, use the cmdlet `Protect-RubrikTag`.

Example: `Protect-RubrikTag -Tag 'Gold' -Category 'Rubrik' -vCenter 'vcenter.demo'`

This will find any virtual machines tagged with **Gold** inside of the **Rubrik** category for the `vcenter.demo` vCenter Server. It will then protect those virtual machines using the **Gold** SLA Domain.

## Protect (Push) Your Custom Tags

If you wish to use your own custom tags that have already been assigned to virtual machines, use the optional `-SLA` parameter to specify the SLA Domain.

Example: `Protect-RubrikTag -Tag 'Production' -Category 'Main_Application' -SLA 'Gold' -vCenter 'vcenter.demo'`

This will find any virtual machines tagged with **Production** inside of the **Main_Application** category for the `vcenter.demo` vCenter Server. It will then protect those virtual machines using the **Gold** SLA Domain. This is handy for re-using existing tags.