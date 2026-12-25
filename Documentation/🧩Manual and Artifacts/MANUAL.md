# Patch Panel Designer — user manual

← [Wiki home](../README.md)

This manual is in ASD-STE100 Simplified Technical English.

## Purpose

Use this app to design audio and video patch panels and their normalling. It draws the panel in millimetres, lists each pair, and makes labels and fabrication files.

## Before you start

- Use a current web browser.
- Serve the files from a web server. The browser does not load the modules from a `file:` address.
- The panel model list needs the BIM library at `/api/bim`.

## Start the app

1. In the APK.audio OS, open the **Design** group.
2. Select **Audio & Video Patch Panel Designer**.

As an alternative, open `index.html` through your web server. The app then runs standalone.

Inside the CAD, **Save** puts the block in the drawing. Standalone, **Save** writes files to your computer.

## The screen

![Patch Panel Designer](../%F0%9F%93%B8Shots/patch.png)

*Screenshot of `index.html` served standalone: no CAD and no message broker. The page heading in this release says "Panel Buddy", because the two editors share their page design.*

| Area | Contents |
|---|---|
| Top bar | Label Maker, discovery count, Discovered, Open, Save & Return, close |
| Left panel | Name, room, hardware, label specs, form factor, rack units, ports and batch fill |
| Centre | View tabs, tool buttons, connector palette and the panel drawn in mm |
| Bottom | Paired or linear schedule table |

## Operate the app

### Set up the panel

1. Type the panel label and the room.
2. Select the form factor, rack units and ports per row.
3. To use a real product, select **Library** and pick the panel.

### Fill the ports

1. Select a port on the faceplate.
2. Select a connector in the palette, or drag it to the port.
3. Type the labels and wire endpoints in the table.
4. Set the normalling of each pair.

### Make output

1. Select a view: faceplate, drill blueprint or scribble inserts.
2. Select **Export SVG**, **Export DXF** or **Export IFC**.
3. Select **Print 1:1** for labels.
4. Measure the calibration ruler on the paper before you cut labels.

### Save and open

1. Select **Save & Return**.
2. Select **Open** to read a `.json` or `.ifc` file.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| A card shows 404 for `/api/bim/parts` | The BIM library server is not there | Select **Dismiss**. The panel still works; only the model list is empty. |
| A red bar says the message broker is not reachable | No broker | Start the broker, or close the bar and continue. |
| The browser blocks **Open in CAD** | Pop-ups are blocked | Allow pop-ups. The app downloads the DXF instead. |
| A card says the file cannot be read | The file is not JSON, or is not a model of this app | Select a file that this app saved. |
| The window title says Panel Buddy | The page heading was not renamed | No action. The app is the Patch Panel Designer. |

## Limits

- This app has no rear view, no stacked view and no zoom buttons. Use Panel Buddy for them.
- This app does not limit a patchbay to patchbay jacks.
- The page draws slotted rack ear screws. This is a drawing defect.
- The drawing is 2D.
