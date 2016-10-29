### Overview
The **jspcb** JSON configuration file supports everything you can do from the command line alone
and more. It has a simple structure, with input attributes and output attributes.

<pre>
{
    "gerberLayers": {
        "gko":"gerber/ruler/Ruler.GKO",
        "gtl":"gerber/ruler/Ruler.GTL",
        "gts":"gerber/ruler/Ruler.GTS",
        "gto":"gerber/ruler/Ruler.GTO"
    },
    "colors": { 
        "board": "#000",
        "outline": "#000",
        "pad": "#fff",
        "text": "#444",
        "hole": "#000"
    },
    "png": {
        "path": "/tmp/ruler.png",
        "width": 800
    },
    "svg": { 
        "path": "/tmp/ruler.svg"
    }
}
</pre>

### Input Attributes
The input attributes control which data files are read for your data transformation(s)

| Attribute | Description |
| ----: | :---- |
| verbose | Print diagnostic output if true |
| bounds.l | left edge mm position of PCB view box (default is bounding box) |
| bounds.t | top edge mm position of PCB view box (default is bounding box) |
| bounds.r | right edge mm position of PCB view box (default is bounding box) |
| bounds.b | bottom edge mm position of PCB view box (default is bounding box) |
| gerberLayers.gko | Gerber keepout file giving board dimension |
| gerberLayers.gto | Gerber top silkscreen file |
| gerberLayers.gts | Gerber top solder mask file (all exposed copper) |
| gerberLayers.gtl | Gerber top copper file (includes covered traces) |
| gerberLayers.gtp | Gerber top paste file (SMD paste pads) |
| eagle.path | EagleBRD file name |

#### Bounds
The `bounds` attribute specifies the view box for viewing a subsection
of the PCB. The view box will default to the PCB bounding box if the bounding box can be found.
Eagle BRD files provide the bounding box. However, there is, surprisingly, no industry standard
for Gerber file bounding boxes. Altium/Protel use the GKO Gerber file to specify board
outline and **jspcb** will compute the bounding box from the GKO file if provided.

Although other vendors do not follow Altium's GKO convention,
it is common to use zero-width apertures in defining the PCB outline.
For example, SparkFun sfe-gerb274x.cam defines the board outline using
zero-width apertures in the GTL copper layer. This means that you can
use the SparkFun GTL file as a **jspcb** GKO file even if you don't
need its content (perhaps because you are using the GTP top paste layer instead).

If **jspcb** cannot determine the bounding box as described above, the view bounds
must be specified in the JSON configuration file.

#### Gerber file extensions
Different vendors use different extensions for Gerber files. The supported
extensions are compatible with Altium/Protel Gerber files. If you have
different Gerber file extensions, then just map files to their Altium equivalents.

### Output Attributes
Output attributes control what files are generated and what
transformations are applied.

| Attribute | Description |
| ----: | :---- |
| colors.board | CSS color for rendering PCB board (default #ddf) |
| colors.copper | CSS color for rendering PCB board (default #f80) |
| colors.hole | CSS color for rendering holes (default is layer color) |
| colors.outline | CSS color for rendering PCB board (default #f0f) |
| colors.pads | CSS color for rendering SMD pads (default is layer color) |
| colors.rects | CSS color for rendering rectangles (default is layer color) |
| colors.silkscreen | CSS color for rendering PCB silkscreen (default #fff) |
| colors.text | CSS color for rendering text (default is layer color) |
| csv.smdpads | Output file name for CSV file giving data about SMD pads |
| csv.holes | Output file name for CSV file giving data about PCB holes |
| png.path | Output file nam efor PNG image |
| png.width | PNG image width (default 800) |
| svg.path | Output file name for SVG |

#### Colors
Colors are semantic and can be used to color layers and or objects. Object
colors (e.g., "pads") will override layer colors (e.g., "copper") if provided.
Color values are standard CSS (e.g., "#f00", "#ff0000", "red").
