
____

> [!NOTE]
> The `convert` command is deprecated in ImageMagick v7 in favor of `magick`
> (which reads input files before operators, e.g., `magick input.png -resize ...`).

##### To crop an image

```sh
convert -resize x16 -background transparent -gravity center -crop 16x16+0+0 original.png -flatten -colors 256 output.png
```

