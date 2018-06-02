# cond
Evaluates argument, if result is false element gets removed.

Example:
```html
<div dui_cond="@c.stats.strength > 10">
Your strength is above 10!
</div>
```
That div wont be rendered if strength of character is lower or equal 10.