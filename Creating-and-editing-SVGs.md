# Creating the SVG

You can draw the SVG in any program, for example Inkscape, which is [freely available](https://inkscape.org/) and rich in features.

To add interactive parts you need to update the XML which describes the SVG. In Inkscape the best way is with the built in XML editor, under Edit -> XML Editor. Most features are simply added by modifying an element's ID.

# Adding elements

## Sensor reading boxes
![grafik](https://user-images.githubusercontent.com/22192046/201918447-e39833db-9768-48b0-a9d2-8f71ca055506.png)

Most readings will probably be added in their own box. For this you need to first add a rectangle which will be used to contain the values. In principle any element can be used but it must contain the attributes `x`, `y`, `height` and `width`. The example below uses a `svg:rect` element with width 30 and height 15.

The text fields for the sensor name (in this case T_IC_17), units and value will be added automatically by doberview. You simply need to give the element the id `sensorbox_SENSOR`, where SENSOR is the name of the sensor this box will be for. Optionally you can add a suffix separated with a hyphen (allowing multiple sensor boxes with the same sensor in principle). For this example the id could be `sensorbox_T_IC_17` or `sensorbox_T_IC_17-something`.

## Value fields
![grafik](https://user-images.githubusercontent.com/22192046/201919006-e03fca08-b54a-45b8-8697-b71d9e44b116.png)

Sometimes you might want a sensor's value displayed in a non-standard way. For example, here the target of a control loop is shown with a target symbol and no sensor name. To achieve this, add a text field to the image where you want the value to be shown. You need to find the innermost element which contains an XML text node, whose text value is the text that is shown in the image. Set its id to `value_SENSOR`. As for sensor boxes, you can optionally use a hypen to add a suffix. Examples would be `value_T_IC_17` or `value_T_IC_17-something`.

## Sensor details

If you just want to add interactivity to an element to display the sensor details box, give its ID the suffix `-sensdet_SENSOR`, (optionally with a suffix separated by a hyphen) e.g. `fcfill-sensdet_X_GS_01`. Note that in this case underscores in the IDare forbidden, except in the sensor name.

## Valves
![grafik](https://user-images.githubusercontent.com/22192046/201919369-a33b2b9f-637a-41cb-994d-0eed63934792.png)

For binary values, displaying the value is probably not the most efficient way. Here you can use a "valve", which can represent a real valve or any binary value. When the sensor value is 1 (evaluates to true), the element is assigned the class `on`, and when it is zero (evaluates to false) the element gets the class `off`. In order for doberman to assign the classes, you need to give the element the id `valve_SENSOR`, optionally with an ignored hypen-separated suffix. Examples would be `valve_S_GS_04` or `valve_S_GS_04-something`.

You then need to define what will happen to the element when each of these classes is assigned. The best way is to store a `style` tag in the SVG. An example that would turn the valve green when open and black when off follows. Make sure the attributes you want to change with the style sheet are not directly fixed by the element itself (for example, InkScape always adds a fill automatically).

    .on {
      fill:#008000;
    }
    
    .off {
      fill:#808080; 
    }

More complicated examples where different elements behave in different ways can be achieved by assigning additional classes. The following stylesheet can be used to make a pump symbol spin when it is activated. The spinning element is assigned the class `spin`, while `on` or `off` will be added automatically by doberman. In the case of spinning, you would also need to set the `transform-origin` of the spinning elements, on an element-by-element basis, e.g. `transform-origin:11% 57.5%` within the style attribute.

    @keyframes spin {
        from {transform:rotate(0deg);}
        to {transform:rotate(360deg);}
    }
    
    .spinner.on {
      animation: spin 4s infinite linear;
      transform: translate(100px, 100px);
    }

## Visual features
![grafik](https://user-images.githubusercontent.com/22192046/201922751-2a60d329-8445-449d-aa97-9c6d0ecc963e.png)

Parts of the image can also be modified to create complex visualisation using their built-in attributes. In this example the blue rectangle's height is adjusted corresponding the mass of liquid nitrogen also shown in the sensor box. For each attribute to be adjusted, you need to add a `property` tag to the SVG. These all belong in the non-standard tag `metadata`, which you can add directly within the top-level `svg` tag using the XML editor. The property tag needs the following attributes. The XML code for the example shown above is below the list.
  * targetId: the id of the element you want to change (of course, you also need to give the element this id). In this example the blue rectange was assigned the id `n2dewarfill`.
  * targetAttribute: the attribute you wish to modify. Here we want to change the height of the box.
  * offset: a numerical offset to add to the value from the sensor, before changing the attribute
  * scaling: a numerical scaling to apply to the value, before adding the offset. The attribute will be set to `offset + scaling * SENSOR_READING`.
  * sensor: the sensor from which to take the data
  * min: a minimum value for the attribute (to avoid negative heights, and other strange features)
  * max: a maximum value for the attribute (to avoid dewars over-filling and other strange quirks)

For the above image, the XML is below, to give a concrete example. Note that both the height and y have to be modified, since otherwise the top of the box would be fixed, not the bottom.

    <svg:svg 
       ... >
      ....
      <svg:rect
         style="fill:#2c5aa0;fill-opacity:1;stroke:none;stroke-width:1;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1"
         id="n2dewarfill"
         width="45.767387"
         height="35.180824"
         x="12.921951"
         y="38.966217" />
      ...
      <metadata>
        <property
           targetId="n2dewarfill"
           targetAttribute="height"
           offset="-27.776"
           scaling="0.217"
           sensor="M_TS_01" />
        <property
           targetId="n2dewarfill"
           targetAttribute="y"
           offset="101.923"
           scaling="-0.217"
           sensor="M_TS_01" />
      </metadata>
    </svg:svg>