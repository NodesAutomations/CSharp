# ACadSharp

## Overview

- [ACadSharp](https://github.com/DomCR/ACadSharp) is a C# library to read and write AutoCAD files (**DWG** and **DXF**)
- Install from NuGet: `dotnet add package ACadSharp`
- Points use `XYZ` and `XY` from the `CSMath` namespace (installed along with ACadSharp)
- All angles are in **radians**
- Main namespaces

```csharp
using ACadSharp;          // CadDocument, ACadVersion, Color
using ACadSharp.Entities; // Circle, Line, LwPolyline, Arc, TextEntity, MText, Dimensions
using ACadSharp.Tables;   // Layer, LineType
using CSMath;             // XYZ, XY
```

## Sample Code

```csharp
// Create new document, AC1032 = AutoCAD 2018 file format
var doc = new CadDocument(ACadVersion.AC1032);

// Circle at (0,0) with radius 5
var circle = new Circle
{
    Center = new XYZ(0, 0, 0),
    Radius = 5,
};
doc.Entities.Add(circle);

// Save as DWG, your DWG file name
ACadSharp.IO.DwgWriter.Write(@"C:\Temp\sample.dwg", doc);

// Or save as DXF
ACadSharp.IO.DxfWriter.Write(@"C:\Temp\sample.dxf", doc);

Console.WriteLine("Sample DWG file written successfully.");
```

- Common `ACadVersion` values

| ACadVersion | AutoCAD Version |
| ----------- | --------------- |
| `AC1027`    | AutoCAD 2013    |
| `AC1032`    | AutoCAD 2018    |

> **Note:** If your own class is named `DwgWriter`, use the fully qualified name `ACadSharp.IO.DwgWriter` to avoid a name clash.
 
## Circle

```csharp
// Circle at (0,0) with radius 5
var circle = new Circle
{
    Center = new XYZ(0, 0, 0),
    Radius = 5,
};
doc.Entities.Add(circle);
```

## Line

```csharp
// Red line from (5,5) to (10,5)
var line = new Line
{
    StartPoint = new XYZ(5, 5, 0),
    EndPoint = new XYZ(10, 5, 0),
    Color = Color.Red,
};
doc.Entities.Add(line);
```

## Polyline

```csharp
// Open polyline through (0,0) -> (5,5) -> (5,10) -> (10,10)
var polyline = new LwPolyline();
polyline.Vertices.Add(new LwPolyline.Vertex(new XY(0, 0)));
polyline.Vertices.Add(new LwPolyline.Vertex(new XY(5, 5)));
polyline.Vertices.Add(new LwPolyline.Vertex(new XY(5, 10)));
polyline.Vertices.Add(new LwPolyline.Vertex(new XY(10, 10)));
doc.Entities.Add(polyline);
```

## Rectangle

```csharp
var corner = new XY(0, 0);
var width = 20;
var height = 15;
// Closed polyline: lower-left corner at 'corner', width along X, height along Y
var rectangle = new LwPolyline { IsClosed = true };
rectangle.Vertices.Add(new LwPolyline.Vertex(new XY(corner.X, corner.Y)));
rectangle.Vertices.Add(new LwPolyline.Vertex(new XY(corner.X + width, corner.Y)));
rectangle.Vertices.Add(new LwPolyline.Vertex(new XY(corner.X + width, corner.Y + height)));
rectangle.Vertices.Add(new LwPolyline.Vertex(new XY(corner.X, corner.Y + height)));
doc.Entities.Add(rectangle);
```

## Rectangle with Bulge

```csharp
var corner = new XY(20, 15);
var width = 20;
var height = 15;
// Closed polyline: lower-left corner at 'corner', width along X, height along Y
var rectangle = new LwPolyline { IsClosed = true };
rectangle.Vertices.Add(new LwPolyline.Vertex(new XY(corner.X, corner.Y)));
rectangle.Vertices.Add(new LwPolyline.Vertex(new XY(corner.X + width, corner.Y)));
// Bulge applies to the segment that starts at this vertex (top edge, right -> left).
// Bulge = tan(includedAngle / 4): 180° -> tan(45°) = 1, a semicircle.
// Positive = counter-clockwise, so the arc bulges outward (upward) here; use -1 to bulge inward.
rectangle.Vertices.Add(new LwPolyline.Vertex(new XY(corner.X + width, corner.Y + height))
{
    Bulge = Math.Tan(180.0 * Math.PI / 180.0 / 4.0),
});
rectangle.Vertices.Add(new LwPolyline.Vertex(new XY(corner.X, corner.Y + height)));
doc.Entities.Add(rectangle);
```

## Arc

```csharp
var center = new XYZ(20, 0, 0);
var radius = 10;
var startAngleDeg = 180;
var endAngleDeg = 90;
// Arc runs counter-clockwise from start to end angle; ACadSharp expects radians
var arc = new Arc
{
    Center = center,
    Radius = radius,
    StartAngle = startAngleDeg * Math.PI / 180.0,
    EndAngle = endAngleDeg * Math.PI / 180.0,
};
doc.Entities.Add(arc);
```

## Circle with Properties

```csharp
// Red circle at (0,20) with radius 5
var circle = new Circle
{
    Center = new XYZ(0, 20, 0),
    Radius = 5,
    Color = Color.Red,
};
doc.Entities.Add(circle);

// "Section" layer colored green; reuse it if it already exists
if (!doc.Layers.TryGetValue("Section", out var sectionLayer))
{
    sectionLayer = new Layer("Section") { Color = Color.Green };
    doc.Layers.Add(sectionLayer);
}

// Circle at (0,40) with radius 5 on the "Section" layer.
// Its color stays ByLayer, so it shows green from the layer.
var sectionCircle = new Circle
{
    Center = new XYZ(0, 40, 0),
    Radius = 5,
    Layer = sectionLayer,
};
doc.Entities.Add(sectionCircle);

// "DASHED" linetype, same pattern as AutoCAD's acad.lin: 0.5 dash, 0.25 gap.
// Reuse it if it already exists
if (!doc.LineTypes.TryGetValue("DASHED", out var dashed))
{
    dashed = new LineType("DASHED") { Description = "Dashed __ __ __ __ __ __ __ __ __ __ __ __ __ _" };
    dashed.AddSegment(new LineType.Segment { Length = 0.5 });   // positive = dash
    dashed.AddSegment(new LineType.Segment { Length = -0.25 }); // negative = gap
    doc.LineTypes.Add(dashed);
}

// Circle at (0,60) with radius 5, dashed, linetype scale 3 (dash 1.5, gap 0.75)
var dashedCircle = new Circle
{
    Center = new XYZ(0, 60, 0),
    Radius = 5,
    LineType = dashed,
    LineTypeScale = 3,
};
doc.Entities.Add(dashedCircle);
```

## Text

```csharp
// Single-line text (TEXT), height 1; InsertPoint is the bottom-left of the text
var text = new TextEntity
{
    Value = "Hello World!",
    InsertPoint = new XYZ(50, 0, 0),
    Height = 1,
};
doc.Entities.Add(text);
```

## MText

```csharp
// Multiline text (MTEXT), height 2; with MiddleCenter, InsertPoint is the center of the text.
// Use "\P" in Value for a line break, e.g. @"Hello\PWorld!"
var mtext = new MText
{
    Value = "Hello World!",
    InsertPoint = new XYZ(50, 10, 0),
    Height = 2,
    AttachmentPoint = AttachmentPointType.MiddleCenter,
};
doc.Entities.Add(mtext);
```

## Linear Dimension

```csharp
// Horizontal dimension of the rectangle's bottom edge (0,0) -> (20,0), measures 20.
// DefinitionPoint is where the dimension line meets the second extension line,
// so the dimension line sits 5 units below the edge.
var dimension = new DimensionLinear
{
    FirstPoint = new XYZ(0, 0, 0),
    SecondPoint = new XYZ(20, 0, 0),
    DefinitionPoint = new XYZ(20, -5, 0),
    Rotation = 0, // 0 = horizontal, 90° (Math.PI / 2) = vertical
};
doc.Entities.Add(dimension);
dimension.UpdateBlock(); // generate the lines/arrows/text block that CAD programs display
```

## Aligned Dimension

```csharp
// Dimension along the rectangle's diagonal (0,0) -> (20,15), measures 25.
// The dimension line runs parallel to the two points, offset 3 units to one side
var first = new XYZ(0, 0, 0);
var second = new XYZ(20, 15, 0);
var offset = 3.0;

var length = Math.Sqrt(Math.Pow(second.X - first.X, 2) + Math.Pow(second.Y - first.Y, 2));
var direction = new XYZ((second.X - first.X) / length, (second.Y - first.Y) / length, 0);
var perpendicular = new XYZ(direction.Y, -direction.X, 0); // 90° clockwise from direction
var dimension = new DimensionAligned
{
    FirstPoint = first,
    SecondPoint = second,
    DefinitionPoint = second + perpendicular * offset,
};
doc.Entities.Add(dimension);
dimension.UpdateBlock(); // generate the lines/arrows/text block that CAD programs display
```
