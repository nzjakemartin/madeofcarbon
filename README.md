# Made of Carbon

Made of Carbon is a web app for flying through carbon-containing matter with an atom's-eye view. It has 64 materials and 206 forms: diamond and graphite, battery electrodes, plastics and fuels, sugar and DNA, the CO₂ in the air and the chalk in shells. Each form is a measured crystal structure or a computer model, and its info panel says how it was made, what it gets right and what it leaves out.

It opens on the **Objects** board: photos of everyday things (a tealight, a pencil, a carrot, a battery) with numbered circles that fly you into the atoms of each part. The other views are **Scale** (zoom from a diamond or a pencil down to one atom), **Map** (every form placed by its hydrogen and oxygen per carbon atom) and **About**.

Made of Carbon was made for *Made with Carbon*, the 2027 Bayliss Youth Lecture by Jacob Martin for the Royal Australian Chemical Institute (RACI). It is by the [Curtin Carbon Group](https://curtincarbongroup.org) at Curtin University, Perth, Western Australia.

## Running it

The app is a single page, `index.html`, that loads its photos, scale-view data, soot models and LAMMPS downloads from the folders beside it. Serve the folder over HTTP rather than opening the file directly:

```
python3 -m http.server 8000
```

then open <http://localhost:8000/>. It also works from GitHub Pages.

Links:

- `#3D` opens straight into the viewer with red–cyan 3D on (for the QR code on the 3D glasses).
- `#<material>/<form>`, such as `#graphite/hexagonal`, opens that form.

## Folders

| Folder | Contents |
|---|---|
| `objects/` | Cut-out photos for the Objects board |
| `scale/` | Photos and electron-density grids for the Scale view |
| `soot/` | Soot and carbon black aggregate models |
| `lammps/` | A LAMMPS input deck for each form, as a zip and as plain input text |
| `logos/` | Curtin University logo |

## Photo credits

The object photos come from Wikimedia Commons, except the apple cider vinegar, which Jacob Martin photographed. Each Commons cut-out is shared under the same licence as its original photo.

| Object | Photographer | Licence | Source | Changes |
|---|---|---|---|---|
| Seashell | Fritzmann2002 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Commons](https://commons.wikimedia.org/wiki/File:Trachycardium_egmontianum_shells.png) | one shell cut out; brightness and contrast raised |
| Lighter | Anton Zelenov | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0) | [Commons](https://commons.wikimedia.org/wiki/File:Cricket_Lighter_isolated.jpg) | background removed |
| Tealight | Thomas Wydra | Public domain | [Commons](https://commons.wikimedia.org/wiki/File:Teelicht.jpg) | background removed |
| Lemon-lime soft drink | Connor J Williams | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) | [Commons](https://commons.wikimedia.org/wiki/File:Sprite_lemon_lime_1.jpg) | background removed |
| Bar of soap | TheLewisRepublic | Public domain | [Commons](https://commons.wikimedia.org/wiki/File:Soap_in_blue_dish.JPG) | background removed |
| Pencil | Andrew Taylor | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) | [Commons](https://commons.wikimedia.org/wiki/File:Pencil_(6810399874).jpg) | background removed, turned |
| Water filter jug | Smial | [CC BY-SA 2.0 DE](https://creativecommons.org/licenses/by-sa/2.0/de/deed.en) | [Commons](https://commons.wikimedia.org/wiki/File:Haushalts-Wasserfilter.jpg) | background removed |
| Carrot | Andrikkos | Public domain | [Commons](https://commons.wikimedia.org/wiki/File:Karotte.png) | background removed |
| Diamond ring | Cs1791 | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0) | [Commons](https://commons.wikimedia.org/wiki/File:Diamond_engagement_ring_yellow_gold_dr101_s_1300.jpg) | cropped, background removed |
| Baking soda | Michael Francis McCarthy | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) | [Commons](https://commons.wikimedia.org/wiki/File:No_name_sans_nom_baking_soda.jpg) | background removed |
| Apple cider vinegar | Jacob Martin | Jacob Martin’s own photo | | background removed |
| Lithium-ion battery | Raimond Spekking | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Commons](https://commons.wikimedia.org/wiki/File:Anker_AstroMini_(2nd_Gen,_79AN7913S)_-_Li-Ion_battery-6200.jpg) | cell cut out, wires removed |
| Paperclip | Convair / San Diego Air & Space Museum Archives (1964) | Public domain | [Commons](https://commons.wikimedia.org/wiki/File:23_0052407_Convair_Negative_Image_-_Charactron_matrix_with_paperclip_03-04-1964_(53904200708).jpg) | paperclip cut out |

The sources of the structures, models and scale-view images are named in the app, in each form's info panel and in the Scale view.

## Logo

The Curtin University logo is a trademark of Curtin University and is not covered by any licence in this repository.
