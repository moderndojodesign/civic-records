# Civic records

Public records about bills, votes and elected officials, gathered each day from official sources and saved as JSON.

- **Congress:** the House Clerk, the Senate, GovInfo and the congress-legislators project.
- **States and cities:** Open States, the .gov registry, the Census Bureau and Wikidata.
- **St. Louis:** the City of St. Louis and other local government websites.

`data/meta.json` gives the date. In `data/votes.json`, each letter in `cast` belongs to the member at the same place in `data/members.json` from the same day, so always use files from one day together.

These copies can be late or wrong. The official source has the final word. This isn't a government project.
