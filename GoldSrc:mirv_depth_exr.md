<tt>mirv_depth_exr _0_|_1_|_2_</tt>

Allows exporting depth images with 23-bit precision depth to OpenEXR format.

- **0** - **default** / old
- **1** - OpenEXR  
Since HLAE 2.187.7: or FFMPEG if using [[mirv_movie_ffmpeg|GoldSrc:mirv_movie_ffmpeg]] for the depth stream(s)
- **2** - Compressed OpenEXR  
Since HLAE 2.187.7: slower but smaller than 1) (or FFMPEG if using [[mirv_movie_ffmpeg|GoldSrc:mirv_movie_ffmpeg]] for the depth stream(s).

The image has header stored correctly as far as we know, but it might still appear mirrored up-side-down in several programs

# See also

* [[mirv_movie_depthdump|GoldSrc:mirv_movie_depthdump]]
* [[GoldSrc:Commands]]