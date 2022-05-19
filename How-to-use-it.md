
- Load a model in Cura and select it
- Click on the "Custom Supports Cylinder" button on the left toolbar
- Change de value for the support *Size*, *Angle* and *Max Size* in numeric input fields in the tool panel if necessary

![option](https://github.com/5axes/CustomSupportCylinder/blob/master/images/option_n.jpg)

- Click anywhere on the model to place support cylinder there
- **Clicking existing support cylinder deletes it**

- **Clicking existing support cylinder + Ctrl** switch automaticaly to the Translate Tool to modify the position of the support.
- **Clicking existing support + Alt** this shorcut allows you to add a support on a existing support.

* The length of the support is automaticaly set from the pick point to the construction plate.

- Before to slice your model, uncheck the "Generate Support" checkbox in the right panel **(if you want to use ONLY custom supports)**

With the 6 buttons in the plugin windows, it's possible to switch the created geometry between a cylinder, a tube, a cubic, a freeform or a custom support.

>Note: it's easier to add/remove supports when you are in "Solid View" mode

## Common parameters : Size , Angle and Max Size

Size define the size of the support at the model height. You can use the Angle parameter to strengthen the supports by expanding them downwards.

Max Size must be used with the Angle Parameter. If you specify a value for Angle this parameter will limit the size of your support to this dimension .

 
Ie Max Size = 0 and Angle = 20°

![Max Size 0 mm](https://github.com/5axes/CustomSupportCylinder/blob/master/images/max_size_0.jpg)

A value of 30 mm will limite the diameter of the support.

![Max Size 30 mm](https://github.com/5axes/CustomSupportCylinder/blob/master/images/max_size_30.jpg)


## FreeForm Support

For the freeform support, select the shape of the FreeForm model in the Combobox

![Select the Shape](https://github.com/5axes/CustomSupportCylinder/blob/master/images/FreeForm.JPG)

You have the choice between : 
	- cross
	- section
	- pillar
	- bridge
	- arch-buttress
	- t-support
	- custom


![6 FreeFrom Support](https://github.com/5axes/CustomSupportCylinder/blob/master/images/FreeFormType.JPG)

## Particular case of Custom Support 

To create a custom support, you need to clic two points on the model.

![Clic 2 points](https://github.com/5axes/CustomSupportCylinder/blob/master/images/Custom-Mode6.JPG)

