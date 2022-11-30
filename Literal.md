# class `Literal` extends `LiteralBase` [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/literals/literal.js#L13)

This literal type simply defines a pure "literal".
 It will represent any "raw" value you want to insert
 directly into any query. This can be useful for custom
 database operations, math, or anything else you need
 in "raw" form in the database.


**Notes**:
  * **Caution should be taken if using this for values. Values defined by this literal won't ever be escaped.**
### **<a name="method-constructor"></a>method `Literal::constructor`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: `any`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `Literal`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/literals/literal.js#L21)
Construct a pure vanilla "literal" for the underlying database.

 **Arguments**:
  * `literal`: `any`

       The literal value you want to stringify for the underlying database query engine.
  * `options`?: `object`

       Connection, literal, and operation specific options.

 **Return value**: `Literal`


<br>



<br>



