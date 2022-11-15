# Creating the SVG

You can draw the SVG in any program, for example Inkscape, which is [freely available](https://inkscape.org/) and rich in features.

To add interactive parts you need to update the XML which describes the SVG. In Inkscape the best way is with the built in XML editor, under Edit -> XML Editor. Most features are simply added by modifying an element's ID.

# Adding elements

## Sensor reading boxes
![grafik](https://user-images.githubusercontent.com/22192046/201918447-e39833db-9768-48b0-a9d2-8f71ca055506.png)

Most readings will probably be added in their own box. For this you need to first add a rectangle which will be used to contain the values. In principle any element can be used but it must contain the attributes `x`, `y`, `height` and `width`. The example below uses a `svg:rect` element with width 30 and height 15.

The text fields for the sensor name (in this case T_IC_17), units and value will be added automatically by doberview. You simply need to give the element the id `sensorbox_SENSOR`, where SENSOR is the name of the sensor this box will be for. Optionally you can add a suffix separated with a hyphen (allowing multiple sensor boxes with the same sensor in principle). For this example the id could be `sensorbox_T_IC_17` or `sensorbox_T_IC_17-something`.
