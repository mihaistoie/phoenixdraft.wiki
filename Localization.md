## Localization

We use angular filters to format numbers and datetimes.

### Format Numbers

* `phoenix-currency:showSymbol` formats a number as a currency 
* `phoenix-number:places, symbol` formats a number

Examples: 

```
{{amount | phoenix-currency}}      // 1289.33 --> 1 289.33
{{amount | phoenix-currency:true}} // 1289.33 --> $1 289.33

{{number | phoenix-number }}        // 1289.332 --> 1 289.33
{{number | phoenix-number:3,'%'}}   // 1289.3323 --> 1 289.332%
```
### Format Dates

* `phoenix-date` formats a date (using short date format)
* `phoenix-long-date` formats a date  (using long date format)

Examples: 

```
{{date | phoenix-date}}       // '2013-06-10T00:00:00Z' --> 6/10/2013
{{date | phoenix-long-date}}  // '2013-06-10T00:00:00Z' --> 10 June, 2013
```

### Formating numbers and dates in Javascript

Example:

```
(function ($p) {
    var amount = 1289.33;
    console.log($p.locale.money(amount)); // 1 289.33
    console.log($p.locale.money(amount, tru)); // $ 1 289.33

    var number = 1289.3323;
    console.log($p.locale.decimal(number, 2)); // 1 289.33
    console.log($p.locale.decimal(number, 3, '%')); // $ 1 289.332%

    var date = '2013-06-10T00:00:00Z';
    console.log($p.locale.shortDate(date)); // 6/10/2013
    console.log($p.locale.longDate(date)); // 10 June, 2013

})(Phoenix);
```

