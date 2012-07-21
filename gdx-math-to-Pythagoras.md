### Overview

A dependency free artifact containing the gdx math classes is available as [gl_math](https://github.com/bootstraponline/gl_math). The following notes contain details of converting from gdx math to pythagoras.

### Vector2 to Vector

    v.mul -> v.scaleLocal
    v.len(); -> v.length();
    v.sub -> v.subtractLocal
    v.nor -> v.normalizeLocal
    v.dst -> v.distance
    v.crs(v2) -> v.cross(v2).y
    v.add -> v.addLocal

v.angle() and v.rotate() in libgdx returns degrees. Pythagoras requires radians.

```java
// Pythagoras angle returns radians so convert to degrees.
v.angle() * MathUtils.radiansToDegrees
return angle < 0 ? angle + 360 : angle;
```

```java
vec.rotateLocal(angle * MathUtils.degreesToRadians);
```

v.tmp can be emulated by creating a static Vector called temp and then using temp.set instead of v.tmp.

Identical

    v.set
    v.x
    v.y
    v.dot