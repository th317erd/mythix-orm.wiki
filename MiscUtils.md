# namespace `MiscUtils`

import `var { Utils: { MiscUtils } } = require('mythix-orm');`

 MiscUtils utilities provide some miscellaneous utility
 functions for assisting with some common operations.

### **<a id="function-collect"></a>function `collect`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`iterator`: `async * iterator`,<br>): `Promise<Array<any>>`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/utils/misc-utils.js#L22)
When provided an async iterator,
 collect all results from the iterator
 until the iterator is exhausted.

 **Arguments**:
  * `iterator`: `async * iterator`

       The async generator iterator to collect items from.

 **Return value**: `Promise<Array<any>>`

   Return the collected results as an array.


<br>

### **<a id="function-valueToDateTime"></a>function `valueToDateTime`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`value`: `number` | `string` | `Date` | [DateTime](https://moment.github.io/luxon/#/),<br>&nbsp;&nbsp;&nbsp;&nbsp;`format`?: `string`,<br>): [DateTime](https://moment.github.io/luxon/#/)** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/utils/misc-utils.js#L52)
Take a timestamp, a string, a Date instance,
 or a Luxon [DateTime](https://moment.github.io/luxon/#/) instance
 and convert the input to a Luxon [DateTime](https://moment.github.io/luxon/#/) instance.

 **Arguments**:
  * `value`: `number` | `string` | `Date` | [DateTime](https://moment.github.io/luxon/#/)

       The value to use to create a new Luxon [DateTime](https://moment.github.io/luxon/#/) instance.
            If this is a `number` or `bigint`, then it will be assumed this is a timestamp, and
            the provided `format` will be ignored. If this is a `string`, the provided `format`
            will be used to parse it into a `DateTime` instance. If this is a `Date` instance, then
            it will be converted to a Luxon `DateTime` instance. A Luxon `DateTime` instance will
            simply be returned.
  * `format`?: `string`

       The Luxon [DateTime](https://moment.github.io/luxon/#/) format used to parse
            the date/time if the provided `value` is a string. This is only required if
            the format is something that Luxon doesn't natively understand (i.e. an ISO format).

 **Return value**: [DateTime](https://moment.github.io/luxon/#/)

   The newly created Luxon `DateTime` instance. If a Luxon `DateTime`
   instance was provided as the `value` argument, then it will simply
   be returned.


<br>



