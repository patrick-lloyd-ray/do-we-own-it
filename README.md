# Do we own it?

One search box over our books, records and films, for checking a shelf in a shop before buying a second copy.

The site is one file, `index.html`, served by GitHub Pages. There is nothing to build.

## Where the lists come from

Each list is a Google Sheet published as CSV (File > Share > Publish to web). The page reads all three every time it is opened, so a change in a sheet shows up without touching this repository. Google can take a few minutes to pass an edit on to the published link.

The three addresses are near the top of the script in `index.html`, in `SHEETS`. If a sheet cannot be read, the page shows the copy of that list saved inside `index.html` and says so under the search box.

## What the page expects in each sheet

Row 1 holds the column headings. Columns are found by name, so they can be moved or added to.

- Books: Title, Author, Genre, Subject, Type, Kids
- Records: Artist, Album, owned
- Films: Film, Year, Director, Format, Received

A record with `owned` unticked, or a film with `Received` unticked, is on the want list.
