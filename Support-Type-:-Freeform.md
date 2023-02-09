Support Style Freeform can be customized via [your own STL geometry](https://github.com/5axes/CustomSupportCylinder/blob/master/models/custom.stl).


- [Arch buttress](https://github.com/5axes/CustomSupportCylinder/blob/master/models/arch-buttress.stl).
- [Cross](https://github.com/5axes/CustomSupportCylinder/blob/master/models/cross.stl).
- [Section](https://github.com/5axes/CustomSupportCylinder/blob/master/models/section.stl).
- [Pillar](https://github.com/5axes/CustomSupportCylinder/blob/master/models/pillar.stl).
- [Bridge](https://github.com/5axes/CustomSupportCylinder/blob/master/models/bridge.stl).
- [T support](https://github.com/5axes/CustomSupportCylinder/blob/master/models/t-support.stl).
- [Custom](https://github.com/5axes/CustomSupportCylinder/blob/master/models/custom.stl).


Select one points on the model. A freeform support starting form this point will be created.

![Freeform support](https://github.com/5axes/CustomSupportCylinder/blob/master/images/freeform_support_options.jpg)

## Checkbox options

Four checkboxes option are available (2.7.1). 

- Set on Y direction : Rotate the support by 90° (Y+ direction). 
- Rotate 180°: Rotate the support by 180° (X- direction).

If both options are checked, rotate the support by 270° (180°+90°) (Y- direction).

- Auto Orientation: Calculate the orientation according to the Convex Hull Boundary of the selected model. In this case the option "Rotate 180°" is not visible.

![Freeform support options](https://github.com/5axes/CustomSupportCylinder/blob/master/images/freeform_support_options_orientation.jpg)

To run this option need to get the information concerning the adherence Convex Hull Boundary ( Area of the Skirt or the Brim) . So if this option is not active the plugin will change this parameter automaticaly. A message is displayed to inform of this modification.

![Message Skirt Activation](https://github.com/5axes/CustomSupportCylinder/blob/master/images/message_skirt.jpg)

In this case if you don't want to use a Brim or a Skirt , set back the Build plate Adhesion type to None after the support creation.



- Scaling in main Directions : If checked Scale the model in All directions and not only on the Z Axis


The Stl files used to define these supports are stored in the [models] directory of the plugin. An [OpenScad File](https://github.com/5axes/CustomSupportCylinder/blob/master/models/custom.scad) are also present in this directory to customize your own files.

## Sub Custom type
### Cross 
![Cross](https://github.com/5axes/CustomSupportCylinder/blob/master/images/cross.jpg).
### Section 
![Section](https://github.com/5axes/CustomSupportCylinder/blob/master/images/section.jpg).
### Pillar 
![Pillar](https://github.com/5axes/CustomSupportCylinder/blob/master/images/pillar.jpg).
### Bridge 
![Bridge](https://github.com/5axes/CustomSupportCylinder/blob/master/images/bridge.jpg).
### T support
![T support](https://github.com/5axes/CustomSupportCylinder/blob/master/images/t-support.jpg).
### Arch Butress 
![Arch butress](https://github.com/5axes/CustomSupportCylinder/blob/master/images/arch-butress.jpg).

![Arch butress on Wikipedia](https://upload.wikimedia.org/wikipedia/commons/thumb/4/46/Arc.boutant.abbaye.aux.Hommes.png/399px-Arc.boutant.abbaye.aux.Hommes.png).

### Custom 
![Custom](https://github.com/5axes/CustomSupportCylinder/blob/master/images/custom.jpg).

### Dedicate settings for Custom support.

In oder to get a complete support creation , the option ***Support placement*** must be set to *EveryWhere*. As this option is only available if the option ***Support Generation*** is **enabled**. Temporarily enable ***Generate Support***, enable the ***Support placement*** option, then disable back ***Support Generation***.

A Custom support with the *EveryWhere* option :
![Support Placement Every Where](https://github.com/5axes/CustomSupportCylinder/blob/master/images/SupportPlacementEveryWhere.jpg)

A Custom support with the *Touching BuildPlate* option. Is this case the support is not complete :
![Support Placement Touching Build Plate](https://github.com/5axes/CustomSupportCylinder/blob/master/images/SupportPlacementTouchingBuildPlate.jpg)

