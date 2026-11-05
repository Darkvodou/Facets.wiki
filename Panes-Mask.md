# Panes Mask

As a mask, `#panes` matches every glass pane: `glass_pane` and all stained glass panes.

```
//replace #panes air
//gmask #panes
```

As a pattern, `#panes` places a random glass pane for each block. A replaced pane keeps its connections, so a window gets mixed colors without changing its shape.

```
//replace #panes #panes
```

For the glass blocks and the panes together, see [[Glass Mask]].

![Panes replaced with #panes](images/panes-mask.png)
