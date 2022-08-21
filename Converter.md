The [Converter](https://github.com/EmortalMC/Rayfast/blob/main/src/dev/emortal/rayfast/util/Converter.java) class is a helper class used to automate converting between arbitrary class you may want to register and our classes.

An example of it's usage:
```java
// Register the Point class to generate a cube with minZ = -5 and maxZ = 5.
Area3d.CONVERTER.register(Point.class, point ->
    Area3dRectangularPrism.of(
            -point.x, -point.y, -5,
            point.x, point.y, 5
    )
);

Point point = new Point(5, 6);


// Create a cube from the converter
Area3d cube = Area3d.CONVERTER.from(point);
```