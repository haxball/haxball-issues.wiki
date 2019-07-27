Collision flags are what haxball's physics uses to determine what which objects collide with each other and which objects ignore each other.

Each flag represents a group or category.

Physical objects like discs vertexes segments and planes have two sets of flags: cGroup and cMask.

### cGroup
cGroup stands for collision group. With this property an object expresses which groups it belongs to.
For example, normally players belong to the "blue" or "red" groups while segments and vertexes use the "wall" group by default.

### cMask
cMask stands for collision mask. This property expresses which groups an object can collide with. Usually this is set to "all" meaning it can collide with almost any other object.

Object A and B will collide if and only if the intersection of A.cGroup and B.cMask is not empty **AND** the intersection of B.cGroup and A.cMask is not empty.

In javascript this would be expressed as:
```js
(objA.cGroup & objB.cMask!= 0) && (objB.cGroup & objA.cMask != 0)
```
Do not confuse `&` operator with `&&`, the former is a bitwise operator while the latter is boolean.

Haxball expresses collision groups and mask as [Bit Fields](https://en.wikipedia.org/wiki/Bit_field) in the Headless Host API.