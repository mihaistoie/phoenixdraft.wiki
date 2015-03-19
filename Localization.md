## Localization

We use angular filters to format numbers and datetimes.

### Format Numbers

* `money:showSymbol` formats a number as a currency 
* `decimal:places, symbol` formats a number

Examples: 

```
{{amount | money}}      // 1289.33 --> 1 289.33
{{amount | money:true}} // 1289.33 --> $1 289.33

{{number | decimal }}        // 1289.332 --> 1 289.33
{{number | decimal:3,'%'}}   // 1289.3323 --> 1 289.332%
```
### Format Dates

* `shortdate` formats a date (using short date format)
* `longdate` formats a date  (using long date format)

Examples: 

```
{{date | shortdate}} // '2013-06-10T00:00:00Z' --> 6/10/2013
{{date | longdate}}  // '2013-06-10T00:00:00Z' --> 10 June, 2013
```

### Formating numbers and dates in Javascript

Example:

```
(function ($p) {
    var amount = 1289.33;
    console.log($p.locale.money(amount)); // 1 289.33
    console.log($p.locale.money(amount, true)); // $ 1 289.33

    var number = 1289.3323;
    console.log($p.locale.decimal(number, 2)); // 1 289.33
    console.log($p.locale.decimal(number, 3, '%')); // $ 1 289.332%

    var date = '2013-06-10T00:00:00Z';
    console.log($p.locale.shortDate(date)); // 6/10/2013
    console.log($p.locale.longDate(date)); // 10 June, 2013

})(Phoenix);
```

