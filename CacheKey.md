# class `CacheKey` [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/model.js#L19)

Used as a unique key for cache.
 Caches will generally be stored in
 a Map, and since a Map's keys can
 be any instance, we use a "CacheKey"
 object on Models that will change
 when they are dirty. This will allow
 downstream libraries to use this "dirty"
 key as a cache key.


### **<a name="method-constructor"></a>method `CacheKey::constructor`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`number`: `number`,<br>): `CacheKey`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/model.js#L29)
A "number" argument is provided here
 as a way to get an "id" from a CacheKey.
 Another way to view this "number" is
 a cache version. This number is incremented
 every time a model's fields get dirty.

 **Arguments**:
  * `number`: `number`

       An incrementing number, or "version" for the CacheKey.

 **Return value**: `CacheKey`


<br>

### **<a name="method-valueOf"></a>method `CacheKey::valueOf`(): `number`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/model.js#L37)
Return the "number" or "version"
 of this CacheKey.

 **Return value**: `number`


<br>



<br>



