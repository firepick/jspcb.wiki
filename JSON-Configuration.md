### Overview
The **jspcb** JSON configuration file supports everything you can do from the command line alone
and more. It has a simple structure, with input attributes and output attributes.

### Input Attributes
The input attributes control which data files are read for your data transformation(s)

| Attribute | Description |
| :----: | :----: |
| verbose | Print diagnostic output if truee |
| bounds.l | left edge of PCB bounding box (mm) |
| bounds.t | top edge of PCB bounding box (mm) |
| bounds.r | right edge of PCB bounding box (mm) |
| bounds.b | bottom edge of PCB bounding box (mm) |
| gerberLayers.gko | Gerber keepout file giving board dimension |
| gerberLayers.gto | Gerber top silkscreen file |
| gerberLayers.gts | Gerber top solder mask file (all exposed copper) |
| gerberLayers.gtl | Gerber top copper file (includes covered traces) |
| gerberLayers.gtp | Gerber top paste file (SMD paste pads) |
| eagle.path | EagleBRD file name |

### Output Attributes
Output attributes control what files are generated and what
transformations are applied.

| Attribute | Description |
| :----: | :----: |
| colors.board | CSS color for rendering PCB board (default #ddf) |
| colors.outline | CSS color for rendering PCB board (default #f0f) |
| colors.copper | CSS color for rendering PCB board (default #f80) |
| colors.silkscreen | CSS color for rendering PCB silkscreen (default #fff) |
| colors.hole | CSS color for rendering holes (default #000) |
| colors.pads | CSS color for rendering SMD pads (default #000) |
| colors.text | CSS color for rendering text (default #fff) |
| csv.smdpads | Output file name for CSV file giving data about SMD pads |
| csv.holes | Output file name for CSV file giving data about PCB holes |
| png.path | Output file nam efor PNG image |
| png.width | PNG image width (default 800) |
| svg.path | Output file name for SVG |
