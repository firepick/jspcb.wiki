### Generating computer vision PCB matching templates
A common pick and place (PnP) challenge is to pinpoint the printed circuit
board location with respect to the PnP machine. PCB calibration is
commonly accomplished using computer vision to match a fiducial marker.
To support PnP automation, the industry normally requires that
the board designer place multiple [PCB fiducials](http://www.denatechnologies.com/capabilities/pcb-fiducial-guidelines/)
on a board so that the PnP machines can calibrate PCB position.

For DIY hobbyists, creating ad hoc PCBs in low volumes, it may be interesting to
skip PCB fiducials and just use the PCB itself as a matching template.
Specifically, we can use **jspcb** to generate a computer vision matching template 
from the Gerber files alone.

Let's take the [AdaFruit PCB Ruler](https://www.adafruit.com/products/1554) as an example:

<a href="https://raw.githubusercontent.com/firepick/jspcb/master/doc/ruler-cam.jpg"> 
    <img src="https://raw.githubusercontent.com/firepick/jspcb/master/doc/ruler-cam.jpg" height=200px></a>

We run **jspcb** with [gerber-template.json](https://github.com/firepick/jspcb/blob/master/json/gerber-template.json):

`jspcb -j json/gerber-template.json`

We don't want to use the entire PCB as a matching template. Instead, we want to use just a small section.
The `bounds` attribute of the **jspcb** JSON transformation file lets us choose that PCB subsection easily.
Using the Gerber files, **jspcb** quickly generates an image of the PCB that looks surprisingly realistic:

<a href="https://raw.githubusercontent.com/firepick/jspcb/master/doc/ruler-tmplt.png"> 
    <img src="https://raw.githubusercontent.com/firepick/jspcb/master/doc/ruler-tmplt.png" height=200px></a>

With template in hand, we can use FireSight to locate our template in the camera image:

`firesight -p json/matchtemplate.json -i doc/ruler-cam.jpg -Dtmplt=/tmp/ruler-tmplt.png -o /tmp/match.png`

FireSight quickly matches the PCB subsection and tells us that a single match occurred at (160,229):

<pre>
{
  "s1":{},
  "matches":{
    "rects":[
      {
        "x":160.0,
        "y":229.0,
        "width":100.0,
        "height":100.0,
        "angle":-0.0,
        "corr":"1"
      }
    ],
    "maxVal":"0.673155",
    "matches":1
  },
  "s3":{}
}
</pre>

<a href="https://raw.githubusercontent.com/firepick/jspcb/master/doc/ruler-match.png"> 
    <img src="https://raw.githubusercontent.com/firepick/jspcb/master/doc/ruler-match.png" height=200px></a>

Yay! We located our PCB!

### Considerations
FireSight uses OpenCV _matchTemplate_ to match a template within an image. It does so by "sliding the template over the image", 
and will return the position with the highest pixel-to-pixel correspondence. Because the correspondence is pixel-by-pixel,
we have to make sure that our matching template is the same pixels/mm scale as the image. In other words, we need to know
how far away the PCB is so that we can calculate its image width. That image width allows us to calculate the PNG
width of our template for **jspcb**.
