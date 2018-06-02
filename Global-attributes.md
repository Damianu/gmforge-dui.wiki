# cond
Evaluates argument, if result is false element gets removed.

Example:
```html
<div dui_cond="@c.stats.strength > 10">
Your strength is above 10!
</div>
```
That div wont be rendered if strength of character is lower or equal 10.

# edit
Makes element editable field linked to character's property

Example:
```html
<div><b>Armor Class&nbsp;</b><span dui_edit="counters.ac"></span></div>
```

# editval

Specifies what value of property should be changed, to be used with edit.

Possible values: current, min, max

Example:
```html
<div><b>Hit Points&nbsp;</b><span dui_edit="counters.hp"></span>&nbsp;/&nbsp;<span dui_edit="counters.hp" dui_editval="max"></span>&nbsp;<i>(traverse{counters.hit.current})</i></div>
```