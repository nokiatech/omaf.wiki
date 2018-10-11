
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

