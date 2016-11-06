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
| bounds.l | left edge mm position of PCB bounding box (calculated by default) |
| bounds.t | top edge mm position of PCB bounding box (calculated by default) |
| bounds.r | right edge mm position of PCB bounding box (calculated by default) |
| bounds.b | bottom edge mm position of PCB bounding box (calculated by default) |
| gerberLayers.gko | Gerber keepout file giving board dimension |
| gerberLayers.gto | Gerber top silkscreen file |
| gerberLayers.gts | Gerber top solder mask file (all exposed copper) |
| gerberLayers.gtl | Gerber top copper file (includes covered traces) |
| gerberLayers.gtp | Gerber top paste file (SMD paste pads) |
| eagle.path | EagleBRD file name  |
| precision | digits of precision (default is 3) |

#### Gerber vs. Vendor file
Gerber files are much faster to process than, for example, the Eagle BRD file, which is XML.
Gerber files also correspond exactly to what you ordered from the PCB house. This makes
Gerber files ideal for pick-and-place image processing.

In contrast, vendor files such as Eagle BRD do offer deeper knowledge than Gerber files can provide.
For example, the Eagle BRD knows what text goes where--the Gerber files will have rasterized text.
The Eagle BRD also knows about component packages. SVG files generated from vendor files will
therefore typically be very compact compared with SVG files generated from Gerber files.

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

| Attribute | Default | Description |
| ----: | :----: | :---- |
| colors.board | #ddf | CSS color for rendering PCB board |
| colors.border | none | CSS color for view border |
| colors.copper | #f80 | CSS color for rendering PCB board |
| colors.hole | (layer) | CSS color for rendering holes |
| colors.outline | #f0f` | CSS color for rendering PCB board |
| colors.pads | (layer) | CSS color for rendering SMD pads |
| colors.rects | (layer) | CSS color for rendering rectangles |
| colors.silkscreen | #fff | CSS color for rendering PCB silkscreen |
| colors.text | (layer) | CSS color for rendering text |
| colors.view | #fff | CSS color for view background |
| colors.viewBorder | none | CSS color for view border |
| csv.smdpads | -- | Output file name for CSV file giving data about SMD pads |
| csv.holes | -- | Output file name for CSV file giving data about PCB holes |
| json.path | -- | Output file for JSON PCB description |
| json.holes | false | Include holes in JSON PCB description |
| png.path | -- | Output file nam efor PNG image |
| png.width | 800 | PNG image width  |
| svg.path | -- | Output file name for SVG |
| view.l | bounds.l| left edge mm position of view box |
| view.t | bounds.t| top edge mm position of view box |
| view.r | bounds.r| right edge mm position of view box |
| view.b | bounds.b| bottom edge mm position of view box |

#### Colors
Colors are semantic and can be used to color layers and or objects. Object
colors (e.g., "pads") will override layer colors (e.g., "copper") if provided.
Color values are standard CSS (e.g., "#f00", "#ff0000", "red", "none").

### Command Line Configuration
You can also use the command line to override any JSON configuration property. This is helpful
if you want to tweak a single property, such as the board color:

`jspcb -j json/gerber-smd.json --colors.board "#8f8"`

Note the use of quotes to escape the CSS value. Without the quotes, the sharp sign is a bash comment.
