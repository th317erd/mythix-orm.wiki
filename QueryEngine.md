# class `QueryEngine` extends `QueryEngineBase` [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/query-engine/query-engine.js#L57)

QueryEngine is the "root level" of a query.
 It manages things like `MERGE`, `unscoped`,
 and all the database interfaces, such as `all`,
 `first`, `pluck`, etc...

 Being a Proxy, it will "listen" for key access,
 and lookup models if there is a key access where
 the key name starts with an upper-case letter. In this
 case, it will check the `connection` it owns to see
 if such a model (by name) is registered with the
 connection. If there is, then it will use the model
 found to push a [ModelScope](./ModelScope) onto the "operation stack",
 and then return that to the user. Take the following example:
 ```javascript
 let queryRoot = new QueryEngine({ connection });
 let userModelScope = queryRoot.User;
 ```
 When we attempt to access the key `'User'` on
 the QueryEngine scope, we will find that no such key
 exists on the `QueryEngine` class. Now that no such property is found
 on the `QueryEngine` class, the [ProxyClass](./ProxyClass) will call the method
 `MISSING` on the `QueryEngine`, and this `MISSING` method
 will check the `connection` to see if there is a model
 named `'User'`. The `connection` finds this model, and
 returns it. The `QueryEngine` then takes this model class,
 and uses it to create and return a [ModelScope](./ModelScope)
 using [QueryEngineBase._newModelScope](./QueryEngineBase#user-content-method-_newModelScope). Now
 that we have a [ModelScope](./ModelScope), we can continue
 chaining by looking up a field `queryRoot.User.id`, and
 the process repeats on `ModelScope`, but this time looking
 for a field from the `connection` instead of a model. The
 model owning the field is already known, because we already
 have a `Model` class on our "operation stack" for the query.
 So the field `id` is looked up on the `User` model, and if
 found, returned as a [FieldScope](./FieldScope) using [QueryEngineBase._newFieldScope](./QueryEngineBase#user-content-method-_newFieldScope).


**Notes**:
  * `QueryEngine` is the primary part "the query engine", and so is generally referred to
   simply as the `QueryEngine` as a whole. This is also the case for [ModelScope](./ModelScope),
   and [FieldScope](./FieldScope), and [QueryEngineBase](./QueryEngineBase) which also make up the `QueryEngine`
   as sub-parts, and so are also often referred to simply as "the query engine".

**See also**: [QueryEngineBase](./QueryEngineBase), [ModelScope](./ModelScope), [FieldScope](./FieldScope)

### **<a id="method-all"></a>method `QueryEngine::all`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `Array<Model>`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/query-engine/query-engine.js#L309)
Fetch all rows matching the query from the database.

 By default all rows fetched will be converted into
 [Model](./Model) instances.

 This method will fetch in batches. By default the batch
 size is `500`, but can be modified with the `{ batchSize: number; }`
 `options`. Even though it fetches from the database in batches,
 it won't return until all data has been fetched from the database.

 **Example**:
  * ```typescript
    let smithFamilyUsers = await User.where.lastName.EQ('Smith').all();
    ```

 **Notes**:
   * To stream from the database instead, use the
   [QueryEngine.cursor](./QueryEngine#user-content-method-cursor) method.

 **Arguments**:
  * `options`?: `object`

       Options to pass into the operation. These are generally connection
            specific. However, one option that is always available is the `connection`
            option, which can define the [Connection](./ConnectionBase) to use for the
            operation. This specific operation also has a `batchSize: number;`
            option that can be used to specify the batch size for fetching.

 **Return value**: `Array<Model>`

   An array of all matching root model instances found by the query.


<br>

### **<a id="method-average"></a>method `QueryEngine::average`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](./Field) | `string` | [Literal](./Literal),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `number`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/query-engine/query-engine.js#L520)
Calculate the "average" of all matching rows for
 a single column in the database.

 **Example**:
  * ```typescript
    let averageUserAge = await User.where.average('User:age');
    ```

 **Arguments**:
  * `field`: [Field](./Field) | `string` | [Literal](./Literal)

       A field, fully qualified field name, or literal to average across.
  * `options`?: `object`

       Options to pass into the operation. These are generally connection
            specific. However, one option that is always available is the `connection`
            option, which can define the [Connection](./ConnectionBase) to use for the
            operation.

 **Return value**: `number`

   The "average" of all matching rows for a single column.


<br>

### **<a id="method-constructor"></a>method `QueryEngine::constructor`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`context`: `object`,<br>): `QueryEngine`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/query-engine/query-engine.js#L81)
Construct a new QueryEngine instance.

 **Arguments**:
  * `context`: `object`

       The "root" "operation context" for the query. This is required to contain a
            `connection` property, with a valid [Connection](./ConnectionBase) instance as a value. Besides that, you can apply
            any properties you want here, and they will be available on all "operation contexts".

 **Return value**: `QueryEngine`


<br>

### **<a id="method-count"></a>method `QueryEngine::count`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`?: [Field](./Field) | `string` | `literal`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `number`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/query-engine/query-engine.js#L557)
Count the number of matching rows.

 A `field` can be provided, which is used as the column to count on.
 If a `DISTINCT` operation is used in the query, then the `DISTINCT`
 field will be used for counting, regardless of what `field`
 you specify. If no `field` is provided, then all fields (`*`)
 is assumed.

 **Example**:
  * ```typescript
    let smithFamilySize = await User.where.lastName.EQ('Smith').count();
    ```

 **Notes**:
   * Due to database limitations, it can sometimes be difficult or
   impossible in the underlying database to use an `ORDER`, `LIMIT`, or `OFFSET`,
   with this operation. Because of this, any `ORDER` on the query
   is simply ignored for now (help solving this problem would be
   greatly appreciated!).

 **Arguments**:
  * `field`?: [Field](./Field) | `string` | `literal`

       A field, fully qualified field name, or literal to count on. If
            a `DISTINCT` operation is used in the query, then this argument
            will be ignored, and the field defined on the `DISTINCT` operation
            will be used instead.
  * `options`?: `object`

       Options to pass into the operation. These are generally connection
            specific. However, one option that is always available is the `connection`
            option, which can define the [Connection](./ConnectionBase) to use for the
            operation.

 **Return value**: `number`

   The number of rows that match the query.


<br>

### **<a id="method-cursor"></a>method `QueryEngine::cursor`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `Array<Model>`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/query-engine/query-engine.js#L348)
Fetch all rows matching the query from the database,
 by streaming them, using an async generator.

 By default all rows fetched will be converted into
 [Model](./Model) instances.

 This method will fetch in batches. By default the batch
 size is `500`, but can be modified with the `{ batchSize: number; }`
 `options`. All data being fetched will be "streamed" to the caller
 via an async generator return value.

 **Example**:
  * ```typescript
    for await (let smithFamilyUser of User.where.lastName.EQ('Smith').cursor()) {
      console.log(smithFamilyUser);
    }
    ```

 **Notes**:
   * To collect all results at once instead of streaming,
   use the [QueryEngine.all](./QueryEngine#user-content-method-all) method instead.

 **Arguments**:
  * `options`?: `object`

       Options to pass into the operation. These are generally connection
            specific. However, one option that is always available is the `connection`
            option, which can define the [Connection](./ConnectionBase) to use for the
            operation. This specific operation also has a `batchSize: number;`
            option that can be used to specify the batch size for fetching.

 **Return value**: `Array<Model>`

   An array of all matching root model instances found by the query.


<br>

### **<a id="method-destroy"></a>method `QueryEngine::destroy`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `number`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/query-engine/query-engine.js#L498)
Delete matching rows in the database.

 This method will delete all rows matching the query
 from the database (for only the root model).

 **Example**:
  * ```typescript
    await QueueEntry.where.status.EQ('completed').destroy();
    ```

 **Notes**:
   * This operation will only ever update the "root model"
   table. The "root model" of a query is the first model
   used in the query. For example, `User` is the root model
   in the query `User.where`.

 **Arguments**:
  * `options`?: `object`

       Options to pass into the operation. These are generally connection
            specific. However, one option that is always available is the `connection`
            option, which can define the [Connection](./ConnectionBase) to use for the
            operation.

 **Return value**: `number`

   Return the number of rows that were deleted.


<br>

### **<a id="method-exists"></a>method `QueryEngine::exists`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `boolean`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/query-engine/query-engine.js#L678)
Check if any rows match the query.

 **Example**:
  * ```typescript
    let smithFamilyHasMembers = await User.where.lastName.EQ('Smith').exists();
    ```

 **Arguments**:
  * `options`?: `object`

       Options to pass into the operation. These are generally connection
            specific. However, one option that is always available is the `connection`
            option, which can define the [Connection](./ConnectionBase) to use for the
            operation.

 **Return value**: `boolean`

   Return `true` if at least one row matches the query, or `false` otherwise.


<br>

### **<a id="method-finalizeQuery"></a>method `QueryEngine::finalizeQuery`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`type`: `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): [QueryEngine](./QueryEngine)** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/query-engine/query-engine.js#L707)
Finalize the query before a database operation.

 This method simply proxies the request to [Connection.finalizeQuery](./ConnectionBase#user-content-method-finalizeQuery).
 If no connection can be found (for whatever reason), then `this`
 (the current query) is simply returned.

 **Notes**:
   * This system was designed for "row level permissions" systems,
   or simply to allow models themselves to control how queries are
   carried out against them.

 **Arguments**:
  * `type`: `string`

       The CRUD operation type being performed. Can be one of `'create'`, `'read'`,
            `'update'`, or `'delete'`. The `'create'` operation is currently never used
            by Mythix ORM, since no query is ever involved in an `INSERT` operation; however
            it has been reserved for future use.
  * `options`?: `object`

       The options that were provided by the user to the operation being executed.
            These are the operation options themselves, but can contain properties
            specifically targeted for custom down-stream code.

 **Return value**: [QueryEngine](./QueryEngine)

   Return `this` query, possibly altered by down-stream code.


<br>

### **<a id="method-first"></a>method `QueryEngine::first`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`limit`?: `number` = `1`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `Array<Model>` | `Model`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/query-engine/query-engine.js#L382)
Fetch the first matching row(s) from the database.

 By default all rows fetched will be converted into
 [Model](./Model) instances.

 This method will always apply a `LIMIT` of `limit`, but it
 won't modify the `OFFSET`... so it is possible to get
 the nth item(s) by supplying your own `OFFSET` on the query.

 **Example**:
  * ```typescript
    let firstUser = await User.where.lastName.EQ('Smith').ORDER.ASC('User:lastName').first();
    ```

 **Notes**:
   * An `ORDER` should be applied on the query before
   calling this method... or you might get funky results.

 **Arguments**:
  * `limit`?: `number` *(Default: `1`)*

       The number of rows to fetch from the database. The default is `1`.
  * `options`?: `object`

       Options to pass into the operation. These are generally connection
            specific. However, one option that is always available is the `connection`
            option, which can define the [Connection](./ConnectionBase) to use for the
            operation.

 **Return value**: `Array<Model>` | `Model`

   Return just one `Model` if the `limit` is set to `1`, otherwise
   return an `Array` of `Model`.


<br>

### **<a id="method-getFieldScopeClass"></a>method `QueryEngine::getFieldScopeClass`()** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/query-engine/query-engine.js#L70)
Get the `FieldScope` class for the
 query engine.

 **See also**: [QueryEngineBase.getFieldScopeClass](./QueryEngineBase#user-content-method-getFieldScopeClass)



<br>

### **<a id="method-getModelScopeClass"></a>method `QueryEngine::getModelScopeClass`()** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/query-engine/query-engine.js#L62)
Get the `ModelScope` class for the
 query engine.

 **See also**: [QueryEngineBase.getModelScopeClass](./QueryEngineBase#user-content-method-getModelScopeClass)



<br>

### **<a id="method-last"></a>method `QueryEngine::last`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`limit`?: `number` = `1`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `Array<Model>` | `Model`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/query-engine/query-engine.js#L424)
Fetch the last matching row(s) from the database.

 By default all rows fetched will be converted into
 [Model](./Model) instances.

 This method will always apply a `LIMIT` of `limit`, but it
 won't modify the `OFFSET`... so it is possible to get
 the nth item(s) by supplying your own `OFFSET` on the query.

 This method works by forcing the query `ORDER` to invert itself,
 and then it selects the first `limit` rows from the top.

 **Example**:
  * ```typescript
    // The `ORDER` operation here will be forcefully inverted
    // to select the "last" row from the top.
    let firstUser = await User.where.lastName.EQ('Smith').ORDER.ASC('User:lastName').last();
    ```

 **Notes**:
   * An `ORDER` should be applied on the query before
   calling this method... or you might get funky results.

 **Arguments**:
  * `limit`?: `number` *(Default: `1`)*

       The number of rows to fetch from the database. The default is `1`.
  * `options`?: `object`

       Options to pass into the operation. These are generally connection
            specific. However, one option that is always available is the `connection`
            option, which can define the [Connection](./ConnectionBase) to use for the
            operation.

 **Return value**: `Array<Model>` | `Model`

   Return just one `Model` if the `limit` is set to `1`, otherwise
   return an `Array` of `Model`.


<br>

### **<a id="method-max"></a>method `QueryEngine::max`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](./Field) | `string` | [Literal](./Literal),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `number`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/query-engine/query-engine.js#L601)
Calculate the "maximum" of all matching rows for
 a single column in the database.

 **Example**:
  * ```typescript
    let oldestUserAge = await User.where.max('User:age');
    ```

 **Arguments**:
  * `field`: [Field](./Field) | `string` | [Literal](./Literal)

       A field, fully qualified field name, or literal to calculate on.
  * `options`?: `object`

       Options to pass into the operation. These are generally connection
            specific. However, one option that is always available is the `connection`
            option, which can define the [Connection](./ConnectionBase) to use for the
            operation.

 **Return value**: `number`

   The "maximum" value of all matching rows for a single column.


<br>

### **<a id="method-MERGE"></a>method `QueryEngine::MERGE`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`incomingQuery`: [QueryEngine](./QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): [QueryEngine](./QueryEngine)** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/query-engine/query-engine.js#L222)
Merge one query onto another one.

 This method will merge two queries together
 by "replaying" the provided one onto `this`
 one. For example:
 ```javascript
 let userQuery = User.where.id.EQ(1);
 let roleQuery = Role.where.userID.EQ(User.where.id).name.EQ('admin');
 let finalQuery = userQuery.AND.MERGE(roleQuery);
 // finalQuery == User.where.id.EQ(1).AND.Role.where.userID.EQ(User.where.id).name.EQ('admin');
 ```

 This is almost like a "concatenate" operation, but there are a few notable differences:
 1) The first "logical" operator encountered is always skipped
 2) `PROJECT` operations are skipped by default (but can be merged with the use of `options`)
 3) Any `GROUP_BY`, `ORDER`, or `PROJECT` are *merged* together, instead of replacing the previous operation.

 The first logical operator is skipped for a good reason. It is to allow one to `OR` merge
 the query, or `AND` merge it instead. If we were to simply "concatenate" the stacks together,
 then we might have contexts that look like (pseudo/concept code):
 `[ User, AND, id, EQ(1) ].OR.MERGE([ Role, AND, userID, EQ(...), ... ])`.
 The problem here should be obvious: The `OR` is (nearly) immediately followed by an `AND` in
 the query we are merging with. If we didn't skip the first logical operator, then this would
 nearly always be the case, especially since the `QueryEngine` turns on the `AND` operator
 by default for all new queries. This is why we skip the first logical operator, so that we
 are able to `.AND.MERGE(...)`, or `.OR.MERGE(...)` a query together... a distinction which
 sometimes can be vitally important.

 `PROJECT` operations are skipped by default unless you specify the `options` of `{ projections: true }`.
 This is simply because it often isn't desired to have projections merge over from sub-queries that
 are being merged in... causing extra data to be pulled from the database. Projections in Mythix ORM
 should **always** be deliberate and direct.
 On the other hand, `ORDER` and `GROUP_BY` operations are automatically merged for you by default. The
 reason should be fairly obvious, if two parts of the query need a specific order, or group-by fields,
 then they probably shouldn't be skipped. They can always be skipped if desired by passing the `options`
 of `{ orders: false }`, or `{ groupBys: false }` (or both).

 **Notes**:
   * Because merges (and other operations) can get quite complex, it is recommend that you always
   apply a projection, order, limit, and offset immediately before you use your query to interact
   with the database.

 **Arguments**:
  * `incomingQuery`: [QueryEngine](./QueryEngine)

       The query to merge/replay on-top a clone of `this` query.
  * `options`?: `object`

       Options for the operation. See the table below for a list of possible options:
       | Option | Type | Default Value | Description |
       | ------------- | ---- | ------------- | ----------- |
       | `projections` | `boolean` | `false` | If `true`, then also merge projections together. |
       | `orders` | `boolean` | `true` | If `true`, then also merge order clauses together. |
       | `groupBys` | `boolean` | `true` | If `true`, then also merge group-by clauses together. |
       | `connection` | `Connection` | `this.getConnection()` | The connection to supply to the newly created `QueryEngine`. If none is supplied, then `this.getConnection()` is used to retrieve the connection. |

 **Return value**: [QueryEngine](./QueryEngine)

   Return the newly merged query.


<br>

### **<a id="method-min"></a>method `QueryEngine::min`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](./Field) | `string` | [Literal](./Literal),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `number`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/query-engine/query-engine.js#L579)
Calculate the "minimum" of all matching rows for
 a single column in the database.

 **Example**:
  * ```typescript
    let youngestUserAge = await User.where.min('User:age');
    ```

 **Arguments**:
  * `field`: [Field](./Field) | `string` | [Literal](./Literal)

       A field, fully qualified field name, or literal to calculate on.
  * `options`?: `object`

       Options to pass into the operation. These are generally connection
            specific. However, one option that is always available is the `connection`
            option, which can define the [Connection](./ConnectionBase) to use for the
            operation.

 **Return value**: `number`

   The "minimum" value of all matching rows for a single column.


<br>

### **<a id="method-Model"></a>method `QueryEngine::Model`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`modelName`: `string`,<br>): [ModelScope](./ModelScope)** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/query-engine/query-engine.js#L102)
This method will directly fetch a model by
 name and return a [ModelScope](./ModelScope).

 This can be useful when you have a name collision,
 or when you just want to go the direct route to get
 a model operation in place.

 **Arguments**:
  * `modelName`: `string`

       The model name to fetch and use for the `ModelScope`.

 **Return value**: [ModelScope](./ModelScope)

   A new `ModelScope` using the model found by the name provided.


<br>

### **<a id="method-pluck"></a>method `QueryEngine::pluck`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`fields`: [Field](./Field) | `string` | Array<[Field](./Field)> | `Array<string>`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `Array<any>` | `Array<Array<any>>`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/query-engine/query-engine.js#L659)
Pluck specific fields directly from the database.
 These plucked fields will not be converted into
 model instances, but instead will be returned raw
 to the caller.

 If only a single field is provided for `fields` then
 an array of column values is returned, i.e. `[ ... ]`. If
 however more than one field is specified for `fields`,
 then an array of arrays containing column values is
 returned, i.e. `[ [ ... ], [ ... ], ... ]`.

 **Example**:
  * ```typescript
    let allSmithFamilyHobbies = await User.where.lastName.EQ('Smith').pluck('User:hobby');
    ```

 **Arguments**:
  * `fields`: [Field](./Field) | `string` | Array<[Field](./Field)> | `Array<string>`

       The field(s) to pluck from the database. A single field may be specified.
  * `options`?: `object`

       Options to pass into the operation. These are generally connection
            specific. However, one option that is always available is the `connection`
            option, which can define the [Connection](./ConnectionBase) to use for the
            operation. The option `{ mapToObjects: true }` can be specified to
            map the results to objects, instead of returning arrays of raw values.

 **Return value**: `Array<any>` | `Array<Array<any>>`

   If a single field is specified for `fields`, then an array of column values
   will be returned. If more than one field is specified, then an array of arrays
   of column values will be returned. It matters not if you specify the single field
   directly, or as an array, i.e. `.pluck('User:firstName')` is the same as `.pluck([ 'User:firstName' ])`.
   The engine only cares if "one field" is used... it doesn't care how it receives
   that single field.


<br>

### **<a id="method-sum"></a>method `QueryEngine::sum`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](./Field) | `string` | [Literal](./Literal),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `number`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/query-engine/query-engine.js#L623)
Calculate the "sum" of all matching rows for
 a single column in the database.

 **Example**:
  * ```typescript
    let totalInventoryPrice = await Product.where.sum('Product:price');
    ```

 **Arguments**:
  * `field`: [Field](./Field) | `string` | [Literal](./Literal)

       A field, fully qualified field name, or literal to average across.
  * `options`?: `object`

       Options to pass into the operation. These are generally connection
            specific. However, one option that is always available is the `connection`
            option, which can define the [Connection](./ConnectionBase) to use for the
            operation.

 **Return value**: `number`

   The "sum" of all matching rows for a single column.


<br>

### **<a id="method-toString"></a>method `QueryEngine::toString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`...args`?: `Array<any>`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/query-engine/query-engine.js#L159)
Stringify this query, using the underlying database
 connection. This is similar to a `toSQL` method in other ORMs.
 It isn't exactly that though... because for non-SQL
 database drivers, it might stringify the query into
 something that is non-SQL. By default the query will
 be turned into a string that represents a `SELECT`
 statement (or other type of fetch statement) for the
 underlying database driver.

 **Arguments**:
  * `...args`?: `Array<any>`

       Any arguments you want to pass off to the underlying
            [QueryGenerator.toConnectionString](./QueryGeneratorBase#user-content-method-toConnectionString) method that
            is called to stringify the query.

 **Return value**: `string`

   The query, turned into a "fetch" representation for the underlying
   database driver. For SQL-based databases this would be a `SELECT` statement.


<br>

### **<a id="method-unscoped"></a>method `QueryEngine::unscoped`(): [QueryEngine](./QueryEngine)** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/query-engine/query-engine.js#L130)
This method will reset the query "operation stack"
 back to the root context--and, if possible, to the root
 model scope and root model projection.
 All other operations will be wiped, including
 the any [Model.static defaultScope](./Model#user-content-method-static-defaultScope) that has been
 applied. One would generally call this as the very
 first thing on an query to ensure it has been reset
 back to its primary parts *before* you would
 apply any other operations. For example: `let users = await User.where.unscoped().lastName.EQ('Smith').all();`,
 would "ignore" any [Model.static defaultScope](./Model#user-content-method-static-defaultScope) applied to
 the query, including any default `ORDER` that `defaultScope`
 applied. `User.where.lastName.EQ('Smith').unscoped()` would
 be equivalent to `User.where` (assuming no [Model.static defaultScope](./Model#user-content-method-static-defaultScope)
 is in-play).

 **Return value**: [QueryEngine](./QueryEngine)

   A new query, reset back to only its root context, or the root model
   scope (if there is a root model available on the query). If there
   is a root model available, then its projection will also be applied
   as usual.


<br>

### **<a id="method-updateAll"></a>method `QueryEngine::updateAll`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`attributes`: `object` | [Model](./Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `number`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/query-engine/query-engine.js#L470)
Update all matching rows in the database with
 the attributes provided.

 This method will bulk-write to the rows matching
 the query, using the attributes provided to update
 matching rows. The attributes provided can be a model instance,
 but will generally just be an object of attributes
 (where the key names must match model `fieldName`s).

 **Example**:
  * ```typescript
    // Update all users who are 'inactive' to now be 'active'
    await User.where.status.EQ('inactive').updateAll({ status: 'active' });
    ```

 **Notes**:
   * **This will not call onBefore or onAfter update hooks
   on the model instances**. It is a direct bulk-write
   operation to the underlying database.
   * This operation will only ever update the "root model"
   table. The "root model" of a query is the first model
   used in the query. For example, `User` is the root model
   in the query `User.where`.

 **Arguments**:
  * `attributes`: `object` | [Model](./Model)

       The attributes to update across all rows. The key names of
            this object must be `fieldName`s from the root model of the
            query (**NOT** column names).
  * `options`?: `object`

       Options to pass into the operation. These are generally connection
            specific. However, one option that is always available is the `connection`
            option, which can define the [Connection](./ConnectionBase) to use for the
            operation.

 **Return value**: `number`

   Return the number of rows that were updated.


<br>



<br>



