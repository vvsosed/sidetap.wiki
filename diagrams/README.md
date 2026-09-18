# Diagram sources

Every image on this wiki is generated from the PlantUML source beside it, so
the diagrams can be edited rather than redrawn.

```bash
java -jar plantuml.jar -tpng -o ../images *.puml
```

PNG rather than SVG deliberately: GitHub serves raw SVG as `text/plain`, so it
does not render inside an `<img>` tag.
