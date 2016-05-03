_If you have any more specific questions, chuck us an email [here](mailto:alex_billson@outlook.com)._

__SalesC crashed randomly when processing a sale, am I okay?__

I hope you're okay, as for the program this is an uncommon memory allocation bug thanks to a shoddy line of code in `salesbase.c`. For the most part I have fixed this bug but earlier releases may be more at risk. Your sale should've processed however so no issues there.

__Who is your inspiration for creating this project?__

[Oh I don't know :3 .](https://github.com/macite)

__What was the inspiration for SalesC?__

Using LOTS POS and thinking "surely you could strip this down for a small business". 

__How do I compile the source code on Windows?__

Look into MinGW and possibly Cygwin. Even then the GTK and SQLite3 dependencies are quite the pain.

__Could I really use this product as a POS sale system for my business?__

Yeah probably, for a large store maybe not but for smaller, single till businesses which do not yet have a POS system, SalesC is perfect.
Also it doesn't cost anything, so that's a plus.

__Why C?__

As a challenge I guess, also eliminates a lot of the clunkiness which comes with other languages.

__Do you think you'll get an HD for this?__

Bloody hope so, I lost enough sleep over this to at least deserve a high five or something.