I am a university student, and this is a side project, so I probably won't program the parser to parse settings I don't use for a while. So I made a list of the settings (found in the HandBrake GUI) that my program parses and those that it ignores.

# Dimensions Tab
|Setting|Parsed|
| - | - |
|Horizontal flipping|Yes|
|Rotation|Yes|
|Cropping|Yes|
|Resolution limit|Yes|
|Optimal size|No|
|Allow upscaling|No|
|Scaled size|No|
|Anamorphic|Limited: only auto or off|
|Pixel aspect|No|
|Border fill|No|
|Border color|No|

# Filters Tab
|Setting|Parsed|
| - | - |
|Comb detect|Yes|
|Decomb|Yes|
|Deinterlace|No|
|Chroma smoothing|No|
|Sharpen|No|
|Deblock|No|
|Denoise|Fully|
|Grayscale|No|
|Colorspace|No|

# Video Tab
|Setting|Parsed|
| - | - |
|Format|Yes|
|Extension|Yes|
|Encoder|Yes|
|Encoder preset|No|
|Encoder tune|No|
|Encoder profile|No|
|Encoder level|No|
|Constant quality|No|
|Framerate|No|
|Constant framerate|No|

# Audio Tab
|Setting|Parsed|
| - | - |
|Track|Yes|
|Codec|Yes|
|Bitrate|Yes|
|Mixdown|Yes|
|Name|Yes|   <-- this is *the reason* why this entire project exists
|Samplerate|No|
|Gain|No|
|DRC|No|
|Dither Method|No|

# Subtitles Tab
I haven't even touched subtitle parsing yet, so this is a big ol' no.



