
## Single image mode

Assuming the input is a 360 JPEG image.

1) Use a HEVC encoder, e.g. ffmpeg with X.265 or Kvazaar. 
`ffmpeg -i image360.jpg -c:v libx265 -crf 20 image360.265`

2) Create OMAF Still image file with omafimage.exe
`omafimage.exe --single image360.265 --output image360.heic`

## Image sequence mode

1) Use a HEVC encoder, e.g. ffmpeg with X.265 or Kvazaar. 
Repeat for all input images:
   `ffmpeg -i image360_1.jpg -c:v libx265 -crf 20 image360_1.265`
   `ffmpeg -i image360_2.jpg -c:v libx265 -crf 20 image360_2.265`

2) Create OMAF Still image sequence file with omafimage.exe
`omafimage.exe --single image360_1.265 --single image360_2.265 --output image360sequence.heic`

## Image grid mode

We don't use HEVC tiles for this at the moment, since the idea of HEIF grid is to bypass HEVC level restrictions by splitting large resolution images to smaller ones. Instead, you should crop input to tiles and encode each tile separately. However, the encoder should be able to avoid any references outside picture boundaries, which in still image case is relevant only with intra prediction.

One way to preprocess large JPG input to multiple HEVC streams is the following:
1) Use ImageMagick to do the tiling
`magick.exe convert image360.jpg -crop 2220x1110 -gravity northwest -extent 2220x1110 image-tile.png`

2) Use a HEVC encoder, e.g. ffmpeg with X.265 or Kvazaar. 
Loop through all the created tiles:
`ffmpeg -i image-tile-0.png -c:v libx265 -crf 20 image-tile-0.265`

3) Create OMAF Still image files with omafimage.exe
`omafimage.exe --tiled 2220x1110 image-tile- --output imagegrid360.heic`
