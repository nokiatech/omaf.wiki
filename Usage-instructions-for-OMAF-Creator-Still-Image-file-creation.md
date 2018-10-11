
## Single image mode

## Image grid mode

We don't use HEVC tiles for this at the moment, since the idea of HEIF grid is to bypass HEVC level restrictions by splitting large resolution images to smaller ones. Instead, you should crop input to tiles and encode each tile separately. However, the encoder should be able to avoid any references outside picture boundaries, which in still image case is relevant only with intra prediction.

One way to preprocess large JPG input to multiple HEVC streams is the following:
1) Use ImageMagick to do the tiling

`magick.exe convert desert.jpg -crop 2220x1110 -gravity northwest -extent 2220x1110 desert-tile.png`

2) Use a HEVC encoder, e.g. ffmpeg with X.265 or Kvazaar. 
Loop through all the created tiles:
`ffmpeg -i desert-tile-0.png -c:v libx265 -crf 20 desert-tile-0.265`

3) Create OMAF Still image files with omafimage.exe
omafimage.exe --tiled 2220x1110 desert-tile- 
