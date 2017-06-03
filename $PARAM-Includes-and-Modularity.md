This is all about every common element must be modular in nature. Such as animations, panels, buttons and more. Once a param template is setup it is just a simple copy and paste into an xml and we just change a value or two.

Example - Dialog_Furniture_Background (includes_common xml); https://github.com/mistervee/skin.madnox/blob/master/1080i/Includes_CommonObjects.xml

This background will be used for all dialogs.

1. Establish the common elements

* glow texture - dialog/dialog-glow.png
* background texture - dialog/dialog-back.png
* heading
* line separator under the heading
* page and item count
* bottom separator above line count

2. Code the include and don't worry about using $PARAM yet. Just like this:

    ``<include name="Dialog_Furniture_Background">
        **Content**
    </include>``

3. Adjust the textures to suit (link to textures to go here)

4. Decide on what values need to be interchangeable then add them to the top of the include. In the example we have width height label, labelright, labelalign and labelid. The name can be anything you like. I just call them the same as the tag. Enter you default values. Dont forget the definition tag.

* If you do not define any param at the start of the include the definition tags are not required, it makes more sense to include all the param at the start. A copy and paste from the include is easier, especially if the include is really f**k'n big. With out it you would have to track down all the $PARAM you need to change, thus defeating the purpose of making things easy.

`<include name="Dialog_Furniture_Background">`
	`<param name="width">1114</param>`
	`<param name="height">588</param>`
	`<param name="label"></param>`
	`<param name="labelright">470</param>`
	`<param name="labelalign">left</param>`
	`<param name="labelid"></param>`
	`<definition>`
        `**This is you Regular Include Code**`
        `</definition>`
`</include>`

5. Replace the values in the include. Example for width and height;

One control in the include;

`<control type="image">`
	`<width>1114</width>`
	`<height>470</height>`
	`<texture colordiffuse="$VAR[GlowColorVar]" border="40">dialog/dialog-glow.png</texture>`
`</control>`

Changes to:

`<control type="image">`
	`<width>$PARAM[width]</width>`
	`<height>$PARAM[height]</height>`
	`<texture colordiffuse="$VAR[GlowColorVar]" border="40">dialog/dialog-glow.png</texture>`
`</control>`

6. Add the include to whatever xml you are working on for example DialogAddonSettings.xml

It can simply be called like this. Kodi will then just use the values you defined in the top of your include.

`<include>Dialog_Furniture_Background</include>`

The way it is intended to be called. Copy and paste part of the include

`<include name="Dialog_Furniture_Background">`
	`<param name="width">1114</param>`
	`<param name="height">588</param>`
	`<param name="label"></param>`
	`<param name="labelright">470</param>`
	`<param name="labelalign">left</param>`
	`<param name="labelid"></param>`

In the first line only <include name="Dialog_Furniture_Background"> change the value 'name' to 'content'. Then add the closing tag at the end </include>. We now have this.

`<include content="Dialog_Furniture_Background">`
	`<param name="width">1114</param>`
	`<param name="height">588</param>`
	`<param name="label"></param>`
	`<param name="labelright">470</param>`
	`<param name="labelalign">left</param>`
	`<param name="labelid"></param>`
`</include>`

Change the values what you require. If they don't need to change just remove the param and kodi will use the value you defined in the orginal include. So for addonsettings.xml this is what we have.

`<include content="Dialog_Furniture_Background">`
	`<param name="labelid">20</param>`
	`<param name="labelright">70</param>`
	`<param name="width">1420</param>`
	`<param name="height">592</param>`
`</include>`

On a side Note: only the label id is included as that dialog has a built in control for the heading http://kodi.wiki/view/DialogAddonSettings.xml (off topic but every xml needs to checked to make sure all default controls are included)

A simple example DialogSelect.xml. The default values don't need changing so just define the header label.

`<include content="Dialog_Furniture_Background">`
	`<param name="labelid">1</param>`
`</include>`

7. So for consistency every pop-up dialog will use this include.