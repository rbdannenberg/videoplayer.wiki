Welcome to the VideoPlayerProject wiki!

1. make an OF (open frameworks) application to simply play a quicktime video.

2. modify it to loop the video.

3. modify it to resize the video and play it.

4. modify it to play two videos side by side.

5. modify it to play in response to keyboard input (because it's easy to get keystrokes in OF)

6. add an API for general control of video. Note: there will be more to the API, including something to control the background color, and to display text or still images for the libretto, but we can figure that out later.

    1. `video_count(n)` - prepare to play up to (int) n videos. This will be called once before any other calls, and only once to direct the server to allocate whatever resources are needed to play up to n videos.
        - O2 address: `/vidsrv/count`
        - O2 type string: "i"

    2. `video_prepare(id, filename, x, y, width, height)` - id is a small integer (0 <= id < n) to serve as a label for this video playback instance. filename names the video -- we can assume all videos are in some "magic" directory and avoid absolute path names. x, y, width, height are where to put it (floats), in screen coordinates of a full screen window. If a video has been started with this same id, it is replaced by this one. After video_prepare, video is ready to start, but nothing is displayed yet.
        - O2 address: `/vidsrv/prepare`
        - O2 type string: "isffff"

    3. `video_framerate(id, framerate)` - framerate is a float specifying "natural" frames per second in the video; by default, the framerate is assumed to be 29.97. Note that OpenFrameworks does not have a function to access the *actual* frame rate, so you need to provide it here if you want to control where the video starts and stops.
        - O2 address: `/vidsrv/framerate`
        - O2 type string: "if"

    3. `video_start(id, begin, end, playflag, loopflag)` - show the video named by id on screen. begin is where to start playing; end is where to stop playing (both floats in seconds, default is start at 0, end at the end of the video); playflag is true if the video should actually start playing (otherwise the first frame is shown as a still frame); loopflag is true or false to enable continuous looped playback (video will jump from end back to begin time).
        - O2 address: `/vidsrv/start`
        - O2 type string: "iffii" (not all OSC implementations handle boolean types, so we use 1/0 for true/false)

    4. `video_stop(id)` - stop instance indicated by id; the current frame remains on screen.
        - O2 address: `/vidsrv/stop`
        - O2 type string: "i"

    5. `video_hide(id)` - stop the instance indicated by id and hide the display.
        - O2 address: `/vidsrv/hide`
        - O2 type string: "i"

7. add O2 interface so another process can send commands to the server (I'll fill you in on O2 later)

8. create another process to receive MIDI, implement all of tENT's detailed rules and procedures; this will run in parallel with the OF process.


