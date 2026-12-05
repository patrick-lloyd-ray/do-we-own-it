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

Every sheet can also have a Notes column and a Links column. Both are optional.

## The details panel and the Links column

Clicking a title opens a panel that looks the item up: books in Open Library and Wikipedia, records in Wikipedia and Wikidata, with MusicBrainz for those Wikipedia does not have, films in Wikipedia and Wikidata. Under it, "Find it on" lists Wikipedia, Open Library, Discogs, AllMusic or Criterion. A link that says "search" opens that site's search for the item. One without "search" opens the item's own page.

When the lookup finds nothing, or finds the wrong thing, paste the right address into that row's Links cell. Several addresses can go in one cell, separated by spaces. For each one:

- an address on one of the sites above replaces that site's search link
- an address on any other site is added to the list under the site's name
- a Wikipedia article address is also used for the description and picture, in place of searching

