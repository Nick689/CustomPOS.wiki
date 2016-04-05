##Description
CustomPOS is an Point of Sale program using a LibreOffice spreadsheet for GUI linked to a MySQL database. No data is stored on client side, you only have to backup the server database.
Simple scripts combined with small SQL stored procedures has been written to achieve a friendly and reactive user interface. Listener and Listbox are used to obtain a one page POS interface with the strict minimum number of user validation.

##Features
* Multi-user
* Multi-session
* Easy data export
* Easy to customize
* One button EndofDay totals
* Advanced databased user right management
* Advanced discount/price management with scenarios
* Secured "enough" for newbies

##Not planned features (unless you want to code it)
* Items equivalence-replacement
* Item group composition
* Accounting

##Advancement
Most important features are already implemented so that this program is already in production.
You should find a good reactivity/stability depending on branch/version.
Take care to fully debug/test new version on a test database before using in production.

##Performance
Heavy loads not yet tested, MySQL is responding well with 5 clients connected to a i7-4770K server, I'm planning to move it on a i5-6260U+nvmeSSD
Note: 2 or 3 second client side lag with printing feature on i5-4250U clients.

##Planned features
* Stronger security with the use of macro protection but only available in OpenOffice, not in LibreOffice !??
* Multilingual management
* Statistics per item
* Statistics per customer
* Statistics per period
* Statistics per branch
* Address book

##License
CustomPOS is pubished under GNU GPLv2
* You can copy and distribute this code as it is.
* You can copy and modify this code for personal use.
* If you distribute a program using a modified version of this code you have to publish your code under the same GPL license.


