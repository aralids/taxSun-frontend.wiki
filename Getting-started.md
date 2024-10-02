Perhaps you are new to _taxSun_, so let us explore all its functionalities in this easy-to-follow tutorial.

### 1. Visit the standalone version.
Open [https://taxsun-frontend-production.up.railway.app/](https://taxsun-frontend-production.up.railway.app/) - you'll find that no registration or login are required whatsoever, and a default metagenome is loaded immediately.

<p align="center">
<img src="https://github.com/aralids/taxSun-frontend/blob/main/wiki_material/getting-started-1.png" width="600"/>
</p>

### 2. Hover an element of the plot.
The element is highlighted. You must see a new "Hovering over" section appear left of the plot, displaying details about the taxon that the hovered element represents.

<p align="center">
<img src="https://github.com/aralids/taxSun-frontend/blob/main/wiki_material/getting-started-2.png" width="600"/>
</p>

The details include taxon name, rank, and the counts. The **raw count** signifies how many times the taxon's ID has come up in the TSV file. The **unassigned count** includes the taxon's raw count plus the raw counts of all deleted taxa that had the taxon as a direct ancestor. **Total count** includes unassigned count plus the unassigned counts of all subtaxa of the hovered taxon.

### 3. Click an element of the plot.
The plot is now focused on the subset of the data that has the clicked taxon as root. The section "Current root" left of the plot is updated - it contains the new root taxon's name, rank, and counts, but also its ID and a list of all its supertaxa along with how much of them the root taxon makes up.

<p align="center">
<img src="https://github.com/aralids/taxSun-frontend/blob/main/wiki_material/getting-started-3.png" width="600"/>
</p>

Clicking on _Helotiales_ made it the center of the plot. "Current root" shows its rank, counts, ID and a list of its supertaxa.

### 4. Zoom out.
Click the white center of the plot - direct ancestor of the current root taxon becomes the new root taxon; we have "zoomed out".
Clicking the center of the _Helotiales_ plot zoomed out to _Helotiales_'s direct ancestor - _Leotiomycetes_:

<p align="center">
<img src="https://github.com/aralids/taxSun-frontend/blob/main/wiki_material/getting-started-4.png" width="600"/>
</p>

The list of ancestors in the "Current root" section are shortcuts to zooming out.
Clicking "1.74% of root" in the _Leotiomycetes_ plot zooms out to the most general taxon, root, where we started:

<p align="center">
<img src="https://github.com/aralids/taxSun-frontend/blob/main/wiki_material/getting-started-1.png" width="600"/>
</p>

### 5. Collapse.
You see a checkbox right of the plot that says "Collapse". Clicking it removes all "superfluous" taxa, i.e. taxa with unassigned count = 0 and only one direct successor:

<p align="center">
<img src="https://github.com/aralids/taxSun-frontend/blob/main/wiki_material/getting-started-6.png" width="600"/>
</p>