# JS Types
## Explicit type casting
The easiest way to _explicitly cast data_ to a `string`, `number` or `boolean` type is to use the built-in **`String()`**, **`Number()`**, **`Boolean()`** functions of the same name
* `Number( "10" )   // 10`
* `Number( "some" )  // NaN`
---------
* `Number( null )  // 0`
* `Number( false )  // 0`
* `Number( "" )  // 0`
* `Number( " " )  // 0`
* `Number( [] )  // 0`
* `Number( "\n" )  // 0`
* `Number( "\t" )  // 0`
* `Number( String.fromChartCode(9))  // 0` same code `Number( "\t" )  // 0` String.fromCharCode( cod ) возвращает символ, код которого равен cod

***

* `Number( undefined )  // NaN`
* `Number( "12s" )  // NaN`
* `Number( "4+8" )  // NaN`
* `Number( [ 5, 7, 3 ] )  // NaN`
* `Number( {} )  // NaN`
***

* `Number( true )  // 1`
* `Number( " 12 " )  // 12`
* `Number( 54 )  // 54`
* `Number( 4*"8" )  // 32`
* `Number( [5] )  // 5`
* `Number( [5]+[8] )  // 58`
* `Number( null - true )  // -1`

***
* `String( 10 )  // "10"`
* `Boolean( "43" )  // true`