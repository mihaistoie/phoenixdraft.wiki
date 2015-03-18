## Localization

We use angular filters to format numbers and datetimes.

### Format Numbers


* `phoenix-currency:showCurrencySymbol` formats a number as a currency 
* `phoenix-number:decimalPlaces, symbol`formats a number


Examples: 

```
{{amount || phoenix-currency}}      // 1289.33 --> 12 89.33
{{amount || phoenix-currency:true}} // 1289.33 --> $12 89.33

{{number|| phoenix-number }}        // 1289.332 --> 12 89.33
{{number|| phoenix-number:3,'%' }}  // 1289.3323 --> 12 89.332%

```