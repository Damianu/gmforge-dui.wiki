# Click
Turns parent element into clickable button. Child nodes should be event actions.

Example:
```html
<b>
Click this!
<click>
<executeaction dui_name="Saving Throw" dui_choice="Str">
</click>
</b>
```

# Loop
Gets replaced with elements of array specified as lookup, replaces %key% with index of current element.

Example:
```html
<loop dui_lookup="skills" dui_key="target">
<div dui_cond="traverse{%target%.current}">traverse{%target%.name}</div>
</loop>
```
Displays list of skills that character is profficient with.
```