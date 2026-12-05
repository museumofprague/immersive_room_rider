# Imerssive room Museum of Prague
We are providing technical details on how to prepare audio visual content for the immersive room at Museum of Prague main building at Florenc, Prague, Czech Republic. 

<table>
  <tr>
    <td>
      <img src="./assets/space_empty.jpg" width="100%" />
    </td>
    <td rowspan="2">
      <img src="./assets/space_videomapping_2.jpg" width="100%" />
    </td>
  </tr>
  <tr>
    <td>
      <img src="./assets/space_videomapping_1.jpg" width="100%" />
    </td>
  </tr>
</table>

## Photo
Convert to equirectangular format first, then you can convert to cubemap [online](https://jaxry.github.io/panorama-to-cubemap/). [Source code](https://github.com/jaxry/panorama-to-cubemap). 
## Video
We are using [Pixera media server](https://pixera.one/en/) for projector blending and synchronization. No need to create videomapping, just pass your clean video to Pixera server.

* one wall: 9974x1929px
* floor: 6830 x 2160px
* 10bit 4:2:2 YcBcR
* video codec (HAP) / NotchLC (preffered)
* accepts NDI streams if you need real-time video

You can output single NDI stream texture 4096 x 2880 (width × height) that we offset inside Pixera (our scope) to three surfaces - wall, floor, wall (this simplest and preferred). Note that lower resolution is used for better real-time performance, higher or even native resolution can be used, but there will be significant overhead from encoding into NDI stream plus your rendering pipeline and decoding on the server so the framerate might drop - in case of realtime content we prefer smooth playback to resolution, for the highest quality, prerecorded content is needed. Alternatively you can also output three NDI streams from your app - one for each wall, one for floor. We can also mirror the content to other walls / floor (for example you can output just single stream for walls and one for floor if you don't mind same video on both walls). 

In case you can't output NDI, you can use Spout:
* https://spout.zeal.co/
We provide Spout to NDI proxy to send the Spout texture to Media server. 

### Pre-render video

#### Capture NDI / Spout stream

##### NDI Tools
You can download [NDI Tools](https://ndi.video/tools/). NDI Tools should already include the [NewTek SHQ7 codec]([https://pixera.one/en/](https://www.vizrt.com/support/product-updates/codecs-utilities/newtek-codec-for-windows/)). Output NDI stream from your application, use NDI Tools Studio Monitor to save the stream to disk (it will save it in .mov SHQ7 codec).

Unfortunetly, FFmpeg’s built-in SpeedHQ decoder does NOT support SHQ7 (YUVA422P with alpha, 10-bit-ish NewTek variant). So altought you can encode to HAP with ffmpeg, you can't decode .mov SHQ7 saved from NDI Tools Studio Monitor. For that you will need 3rd party paid plugin such as AfterCodecs for AE. 

##### OBS
You can use free [OBS software](https://obsproject.com/) along with [NDI plugin for OBS](https://github.com/DistroAV/DistroAV/releases) to record NDI streams. Better yet, OBS also supports the direct Spout capture. Unfortunetly, you might be limited by avaliable max resolution inside OBS based on current diplay setting and GPU.

#### Preffered video CODEC
The best quality is achieved using NotchLC codec. The second, slightly worse option is HAP. If you can, render to NotchLC. Info about HAP is below. Pixera server that is installed on the main server PC have built-in capability to [encode to NotchLC](https://help.pixera.one/pixera-251/notch-lc-encoding), NotchLC also provides [plugins](https://www.notch.one/downloads) for Adobe Premiere / After effects / Encoder that can be used. 

#### Convert Video to HAP codec

##### Ffmpeg
HAP codec can be included in ffmpeg build or using 3rd party paid plugins such as AfterCodecs for Adobe After Effects. See more [here](https://hap.video/using-hap.html).

On Windows you can check if your current ffmpeg build support HAP codec with  `ffmpeg -encoders | findstr /i hap`. Example terminal output on Windows: `V.S..D hap  Vidvox Hap`. Or on Linux / MacOS you can check with `ffmpeg -encoders | grep hap`. To converrt the video to HAP use command `ffmpeg -i input.mov -c:v hap output.mov` or `ffmpeg -i yourSourceFile.mov -c:v hap -format hap_q outputName.mov`.

To solve uneven resolution:  `ffmpeg -i test.mp4 -vf "scale=6828:2160" -c:v hap -format hap_q -c:a aac testhap.mov` You need to target resolution divisible by 4 (ie 28 or 32). 

## Audio
We have 12.4 2D speaker layout but we are effectively using 12.1 (all 4 subwoofers are fed from single audio source). 
Speaker positions are provided in normalized coordinates from -1 to +1 with a centroid at (0,0) inside [speaker_layout](https://github.com/museumofprague/immersive_room_rider/blob/main/speaker_preset/muzeum_prahy.json)
* [speaker_layout](https://github.com/museumofprague/immersive_room_rider/blob/main/speaker_preset/decoder_museum_of_prague_12_1.json) includes also AllRAD decoder maxrE matrix weights, 3rd order ambisonics (compatible with IEM Spatial Audio suite & my own Processing library), speakers position defined as angle from the centroid.

### Realtime Spatial Audio

I have released a pull request for my fork of processing sound library that includes ASIO support for windows + I have created completely new library that supports ambisonics in Processing as well and works together with modified processing sound library.

* https://github.com/trackme518/ResonanceSpatialAudio
* https://github.com/processing/processing-sound/pull/113

Give it a star if you like it 🙂. 

These two things together enable pushing spatial audio directly from Processing to speakers without additional DAW. Use library `ResonanceSpatialAudio` and see library example `SoundAsioSpeakers`.

From DAW / FMOD / Unity - what you want is AIIRAD decoder (we recommend IEM Spatial Audio Suite VSTs plugins ) based on speaker layout and their channels and then push to ASIO sound card. More directions and guidelines are coming after more testing and templates will be released. 

## Dimensions
6.998 * 18 meters

<img src="./assets/immersive_space_layout.png" width="100%" />

## Interactivity
* READY We have about 50 ipads 11 tablets at our disposal for interactive input from users (surveys, drawing, games). We can run websocket and https server at the control PC that can be reached from iPads using local WiFi. This way we can have multiplayer, real-time input and show output on large scale video projection. 
* READY There are Lidar sensors along the walls that track the users movement in the immersive room (2D, feet positions) and send the positions using [TUIO protocol](https://www.tuio.org/) on port 3333 that you can recieve.
* IN PROGRESS We are working on implementing realtime spatial audio engine.  


## Lidar - Pharus system
We have 4 2D 360 lidars [PicoScan150](https://www.sick.com/se/en/catalog/products/lidar-and-radar-sensors/lidar-sensors/picoscan100/pics150-01000-core-2-6-io/p/p682000?tab=detail) from Sick installed in the room. We are using [Pharus](https://ars.electronica.art/futurelab/en/pharus/) tracking system from Ars Electronica center. 

Lidar IP addresses (for maintanance only - do not interface directly!): 
* 192.168.0.67 - right back (closest to Langweil model of Prague room)
* 192.168.0.66 - right front
* 192.168.0.65 - left wall back
* 192.168.0.64 - left wall front (closest to the entrance from foyer)
  * port 7503
  * 255.255.255
  * adressing mode: static

picoScan 150 Specs:
* 25m range
* 276 Degree Angle
* 1 Degree Res

## Testing
The mockup app provides you a way to visualize sent texture in 3D and test tracking API without any room hardware ( download binary from [releases](https://github.com/museumofprague/immersive_room_rider/releases) ).

## Touchdesigner Templates
WIP - Planned, approx end of the 2026 or start 2027.

## VVVV Templates
WIP - Planned, approx end of the 2026 or start 2027.

## Unity Templates
WIP - Planned, approx end of the 2026 or start 2027.

### Processing template

Multiple example sketches are provided in [`Processing/`](./Processing). DemoSpace demonstrate the full realtime pipeline (texture sharing + lidar tracking + OSC) and demoSimple shows simple 2D output with tracking API implemented and Spout output in a single texture (start there).

#### Required libraries

Install into your Processing sketchbook (`~/Documents/Processing/libraries/`) — either from the links or from our zipped copies inside [`Processing/libraries/`](./Processing/libraries) (unzip into the `libraries` folder). Note that Syphon is only used to enable testing on MacOS, it is not used in the immersive room as the server is running windows. 

| Library | Source | Local copy |
|---|---|---|
| Syphon | [my fork](https://github.com/trackme518/Java/tree/universal-binary-support) (adds macOS Apple Silicon / universal binary support) — [original](https://github.com/Syphon/Processing) | [Syphon.zip](./Processing/libraries/Syphon.zip) |
| NDI | [NDI for Processing (NDI_p5)](https://github.com/trackme518/NDI_processing) | — |
| Spout | [SpoutProcessing](https://github.com/leadedge/SpoutProcessing) | [spout.zip](./Processing/libraries/spout.zip) |
| TUIO | [TUIO11_Processing](https://github.com/mkalten/TUIO11_Processing) | [TUIO.zip](./Processing/libraries/TUIO.zip) |
| LazyGui | [krab-lab/LazyGui](https://github.com/krab-lab/LazyGui) | [LazyGui.zip](./Processing/libraries/LazyGui.zip) |
| oscP5 | [sojamo/oscP5](https://github.com/sojamo/oscP5) — [original site](https://www.sojamo.com/oscP5/) | [oscP5.zip](./Processing/libraries/oscP5.zip) |
| PeasyCam | [processing/peasycam](https://github.com/processing/peasycam) | [peasycam.zip](./Processing/libraries/peasycam.zip) |

NDI might requires the [NDI Runtime](https://ndi.video/download-the-ndi-runtime/) installed on the machine (to be tested). Alternatively you can use [Spout to NDI](./SPOUT/SPOUTtoNDI_v2027) app (which may run faster - to be tested). 

#### demoSpace — content sender

Reference sender sketch. It composes a single merged texture (4096x2880: left wall / floor / right wall stacked vertically, regions sized by physical extent so surfaces form one continuous canvas — see region constants at the top of `demoSpace.pde`) and shares it via:

* GPU texture sharing (default): **Spout** on Windows, **Syphon** on macOS — zero-copy, fastest
* **NDI** — press `n` to toggle (hint shown top-left, fps top-right); works across the network, costs CPU

It also receives TUIO/OSC cursor messages on port 3333 and draws them into the texture, so it is directly viewable on the Pixera server (which accepts NDI / Spout) or on the room surfaces.

#### mockup — lidar & Pixera simulation

Test companion. It simulates the hardware side of the room:

* acts as a **lidar / Pharus tracker stand-in**: generates people walking through the room (or drag your own cursor) and broadcasts them as TUIO/OSC on UDP 3333, exactly like the real tracking output
* acts as a **Pixera-server stand-in**: receives the shared texture (pick `Spout` / `Syphon` or `NDI` in the *Receiver* radio in the GUI) and shows a 3D preview of the room (wall / floor / wall) with the texture mapped per region — orbit with mouse, double-click to reset the view, toggle flat 2D, walker overlay and transport at runtime

Run both sketches on one machine to verify the whole pipeline before deploying to the room PCs.

## Room 1
Room 1 is located opossite to the immersive room (internally labeled as Room 5). Room 1 contains single screen with native resolution `6130 * 2160 px`.  For realtime applications use `3065 * 1080 px`. Room 1 screen is also served from Pixera media server from the same PC as Room 5. 
