SheetCalc Runtime
========================================================

This is the wiki pages for the SheetCalc Runtime.

Dependencies
---------------------
* [JavaScript](https://github.com/OneWorldSchoolhouse/sheetcalc.js/wiki/JavaScript)
* [TypeScript](https://github.com/OneWorldSchoolhouse/sheetcalc.js/wiki/TypeScript)
* [C#](https://github.com/OneWorldSchoolhouse/sheetcalc.js/wiki/CSharp)

Usage
--------------------------
SheetCalc is simple to use once it is included into your project
* Get/Set a cell value with `sheetCalc.WorkBook.sheetname.cellRef.Value()`
* If you are using the sheetCalc Model design, you are able to load/set a whole object by calling:
  ```JavaScript
  var model = sheetCalc.WorkBook.sheetname.cellRef.GetModel()
  // or
  sheetCalc.WorkBook.sheetname.cellRef.SetModel(model)
  ```
[About](https://github.com/OneWorldSchoolhouse/sheetcalc.js/wiki/About)
