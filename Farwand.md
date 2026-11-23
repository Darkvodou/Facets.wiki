# Farwand

`//farwand` (or `/farwand`) is the FAWE wand that selects at a distance: left click sets the first position on the block you look at, right click the second.

WorldEdit forgets every tool bound with a command when you log out or when the server restarts. Facets keeps your far wands:
- when you log out, and when the server stops, the items holding a far wand are saved with your player data;
- when you log in, the far wand is bound again to these items.

It works on any item, the `//wand` item included (a wooden axe by default): your far wand stays a far wand, WorldEdit does not put the selection wand back on it.

- Tools are bound to an item type, as in WorldEdit: a far wand on a blaze rod works with every blaze rod.
- When you bind something else on the item (`//wand`, a brush, `/none`), the far wand is forgotten at your next log out.
- The far wand comes back with its default settings: a range or a trace mask set on it is not kept.
- After a server crash, the changes since your last log in are lost: nothing is saved while you play.

No permission or configuration: anyone who can use `//farwand` keeps it.
