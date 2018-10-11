# Usage instructions

## Creating OMAF Viewport Dependent DASH streams

In all cases, a configuration json file is needed. A sample can be found in the repository.

### Encoding tiled HEVC bitstreams
Pre-requisite for all the Viewport Dependent cases is that you have pre-encoded HEVC bitstreams with tiles enabled.

Instructions for doing that will be provided shortly.

### Equal resolution subpicture bitstreams on multiple qualities (OMAF Annex D.4.2)

The video.common section should look like this:
<br/>`     "common" : {`
<br/>`         "projection" : "equirectangular",`
<br/>`         "output_mode" : "MultiQ"`
<br/>`     },`
<br/>
The `output_mode` is enumeration indicating the mode in which the streams are generated.
Then you need to give two (or more) input mp4 files that contain HEVC tiled bitstreams, encoded with the same tiling scheme and other parameters, but have different quality setting (target bitrate or QP). 
<br/>The input files need to be specified in the video-section. They are separated by label, which can be anything except `common`.
For example,
<br/>`	  "fg": {`
<br/>`        "filename": "video_fg.mp4",`
<br/>`        "quality": 1		// 1...255 where 1 is the best; if not given, defaults to 1`
<br/>`    },`
<br/>`    "bg": {`
<br/>`        "filename": "video_bg.mp4",`
<br/>`        "quality": 20		// 1...255 where 1 is the best; if not given, defaults to 1`
<br/>`    }`
<br/>Then the output is defined either with `"dash"` or `"mp4"` sections.
<br/>`    "dash": {`
<br/>`        "output_name_base" : "videoMultiQ",		// Basename for the DASH output files`
<br/>`        "media": {`
<br/>`            "segment_name": {`
<br/>`                // $Name$ expands to the value of "output_name_base" or if it is not given, to "output_mode"`
<br/>`                // $Segment$ expands to MPD's "$Number$" or "init" depending on the segment type. Using MPD's $Number$ directly here is not allowed.`
<br/>`                "video":         "$Name$.video.$Segment$.mp4",`
<br/>`                "audio":         "$Name$.audio.$Segment$.mp4",`
<br/>`                "extractor":     "$Name$.extractor.$Segment$.mp4"`
<br/>`            }`
<br/>`        }`
<br/>`    }`
<br/>`    // "mp4" is alternative to "dash". Creates a single mp4 with all tracks (one per tile) and the extractor track, or just a single track if selected so below`
<br/>`    "mp4": {`
<br/>`        "filename": "videoMultiQ.mp4"`
<br/>`    }`
<br/>Default values for the `segment_name` are probably OK for most cases, but make sure the `"output_name_base"` or `"filename"` is what you want.

### Sub-picture bitrstreams with several resolutions for achieving 5K effective ERP resolution (OMAF Annex D.6.2/example 2)
The video.common section should look like this:
<br/>`     "common" : {`
<br/>`         "projection" : "equirectangular",`
<br/>`         "output_mode" : "5K"`
<br/>`      },`
<br/>`output_mode` is enumeration indicating the mode in which the streams are generated.
Then you need to give two input mp4 files that contain HEVC tiled bitstreams, encoded with the same tiling scheme and other parameters, but having different resolutions. The higher quality stream need to have 5120x2560 resolution, and the other one 2560x1280. 
The input files need to be specified in the video-section, in the same way as in the equal resolution case.

### Sub-picture bitrstreams with several resolutions for achieving 6K effective ERP resolution (OMAF Annex D.6.3)
The video.common section should look like this:
<br/>`     "common" : {`
<br/>`         "projection" : "equirectangular",`
<br/>`         "output_mode" : "6K"`
<br/>`     },`
Then you need to give four input mp4 files that contain HEVC tiled bitstreams, encoded with two different tiling schemes and different resolutions, as explained in the OMAF spec Annex D.6.3. However, cropping should be left for the OMAF processing phase. So the following input files are needed:
* 6144x3072, encoded with non-uniform 8x3 tiles (as illustrated in Figure D.8)
* 3072x1536, encoded with non-uniform 8x3 tiles (as illustrated in Figure D.8)
* 3072x1536, encoded with non-uniform 4x3 tiles (as illustrated in Figure D.8)
* 1536x768, encoded with non-uniform 4x3 tiles (as illustrated in Figure D.8)
The input files are then specified in the following way (labels are only illustrative):
<br/>`	 "fg": {`
<br/>`       "filename": "video6k_fg.mp4",`
<br/>`       "quality": 1		// 1...255 where 1 is the best; if not given, defaults to 1`
<br/>`   },`
<br/>`   "bg": {`
<br/>`       "filename": "video3k_bg.mp4",`
<br/>`       "quality": 20		// 1...255 where 1 is the best; if not given, defaults to 1`
<br/>`   },`
<br/>`   "fg_polar": {`
<br/>`       "filename": "video3k_fg_pola<br/>r.mp4",`
<br/>`       "quality": 10		// 1...255 where 1 is the best; if not given, defaul<br/>ts t<br/>o 1`
<br/>`   },`
<br/>`   "bg_po<br/>lar": {`
<br/>`       "filename": "video1_5k_bg_pola<br/>r.mp4",`
<br/>`       "quality": 100		// 1...255 where 1 is the best; if not given, defaul<br/>ts to 1`
<br/>`    }`
<br/>
The cropping, explained in the Annex D.6.3, is preconfigured in the code and applied to the videos automatically. The video resolutions and tilecounts are used as keys to identify the streams, the labels are just used for output filenames.
