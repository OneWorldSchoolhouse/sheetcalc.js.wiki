SheetCalc JavaScript Runtime Dependencies
===================================================

SheetCalc JavaScript Runtime are the runtime libraries needed to run JavaScript converted SheetCalc code.

1. You will need the following:
  * Download `formula.standalone.js` from [here](https://github.com/sutoiku/formula.js)
  * Download `sheetCalc.js` from [here](https://raw.githubusercontent.com/OneWorldSchoolhouse/sheetcalc.js/master/dist/sheetCalc.min.js)

2. Run the conversion tool in Excel and obtain `sheetCalc.generated.js`

3. Include all of these into your html file:
```html
<script src="path/formula.standalone.js"></script>
<script src="path/sheetCalc.js"></script>
<script src="path/sheetCalc.generatedjs"></script>
```

4. Good Luck, and my the odds be every in your favor!
