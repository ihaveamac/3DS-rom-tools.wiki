* **CTR** - Development codename for Nintendo 3DS
* **KTR** - Development codename for New Nintendo 3DS

----

* **CXI** - CTR Executable Image
  Contains:
  * NCCH Header
  * Extended Header
  * Logo region (optional)
  * Plain region (optional)
  * ExeFS (optional)
  * RomFS (optional)
* **CCI** - CTR Cart Image  
  Used on game cards. Usually has the extension .3ds, or .cci for developer images.
* **CFA** - CTR File Archive  
  Contains:
  * NCCH Header
  * ExeFS (optional, no ARM11 code)
  * RomFS (optional)
* **CIA** - CTR Importable Archive  
  Can be installed on a developer unit or retail console with signature patches (e.g. via Custom/Modified Firmware). Contains:
  * Certificate chain
  * Ticket
  * Title metadata
  * Contents
  * Meta region (optional)

----

* **ExeFS** - Executable Filesystem  
  Contains the code, banner, and icon. On titles for versions below 5.0.0-11, the Logo is also included.
* **RomFS** - Read-Only Filesystem
* **Logo** - Logo region  
  Contains the "Nintendo 3DS" logo animation when launching an application.
* **Plain region** - Plain region  
  Contains information about the SDK version and other tools used.
* **RSF** - ROM Spec File
