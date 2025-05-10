q5's built-in canvas recorder provides a simple way to record videos of your canvas!

It's powered by [MediaRecorder](https://developer.mozilla.org/docs/Web/API/MediaRecorder/MediaRecorder), which prioritizes low-latency super fast recording.

Yet, recording large canvases is an intensive process, so your
computer still may not be able to do it in real time. If real-time
interaction while recording is a priority, consider reducing
the canvas' size, frame rate, and/or recording bitrate.

## Limitations

You may want to consider using a screen capture tool like [OBS Studio](https://obsproject.com) instead, due to MediaRecorder's limitations.

HDR video encoding is not yet supported by any web browser.

Consistent frame rates are not guaranteed. This means videos require re-encoding before they can be edited in QuickTime, Da Vinci Resolve, and other video editing software.

## Re-Encoding

To re-encode videos at a consistent frame rate and higher compression level (for a smaller file size), use a tool like ffmpeg or HandBrake.
