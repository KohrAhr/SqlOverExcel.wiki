# Welcome to the SqlOverExcel wiki!

Purpose: 
- run SQL query (MS Access compatible) over MS Excel file 

Allowed file types:
- XLSX -- Excel Workbook (Office 2010..Office 2016)
- XLSM -- Excel Macro-Enabled Workbook
- XLSB -- Excel Binary Workbook
- XLS  -- Excel 97-2003 Workbook

Requirements:
1) .Net framework 4.5.2
2) Microsoft ACE.OLEDB provider, version 12.0...16.0 is required.

_Download Microsoft Access Database Engine 2010 Redistributable from https://www.microsoft.com/en-us/download/details.aspx?id=13255_

_Download Microsoft Access Database Engine 2016 Redistributable from https://www.microsoft.com/en-us/download/details.aspx?id=54920_

## Sample
Source file:

![](http://1click.lv/t1.jpg)

![](http://1click.lv/t2.jpg)

Result:
![](http://1click.lv/r.jpg)


> C:\Temp\Excel>SqlOverExcel.exe -in="C:\Temp\Excel\TwoWorksheets.xlsx" -query="SELECT [Table1$].[ID], [Table2$].[ValueAddon], [Table1$].[TextValue] FROM [Table1$] LEFT JOIN [Table2$] ON [Table1$].[IKeyID] = [Table2$].[ID]" -acever=12.0
>
>
> SQL Query execution running at: 6:22:21 PM
>
> |
>
> SQL Query execution completed at: 6:22:21 PM
>
>
> 12      Super 1       Test 100
>
> 14      Super 2       Test 200
>
> Press any key for continue...

