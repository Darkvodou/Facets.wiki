# Hotbar Mask

As a mask, `#fhotbar` matches every block of a type in your hotbar, whatever its state (all the oak stairs, whatever their facing).

```
//replace #fhotbar stone
```

As a pattern, `#fhotbar` places a random block of your hotbar for each block. Each slot counts once: a block in two slots comes twice as often.

```
//set #fhotbar
//br sphere #fhotbar 5
```

- Only the items that are blocks are taken: swords, sticks and empty slots are ignored.
- The hotbar is read when the command is run: changing it afterwards does not change a brush already set.
- Only a player can use it.
