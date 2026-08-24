
# Basic usage

This quickstart does not cover everything, but to see all features with examples, check out the sample project.

## Start a video recording to a file using default settings:

```csharp
        using ScreenRecorderLib;
        
        Recorder _rec;
        void CreateRecording()
        {
            string videoPath = Path.Combine(Path.GetTempPath(), "test.mp4");
            _rec = Recorder.CreateRecorder();
            _rec.OnRecordingComplete += Rec_OnRecordingComplete;
            _rec.OnRecordingFailed += Rec_OnRecordingFailed;
            _rec.OnStatusChanged += Rec_OnStatusChanged;
	        //Record to a file.
	        string videoPath = Path.Combine(Path.GetTempPath(), "test.mp4");
            _rec.Record(videoPath);
        }
        void EndRecording()
        {
            _rec.Stop(); 
        }
        private void Rec_OnRecordingComplete(object sender, RecordingCompleteEventArgs e)
        {
	    //Get the file path if recorded to a file
            string path = e.FilePath;	
        }
        private void Rec_OnRecordingFailed(object sender, RecordingFailedEventArgs e)
        {
            string error = e.Error;
        }
        private void Rec_OnStatusChanged(object sender, RecordingStatusEventArgs e)
        {
            RecorderStatus status = e.Status;
        }
```

### Pass a stream object instead of a file path:
```csharp
            Stream stream = File.Create(videoPath);   
            _rec.Record(stream);
```

### Take a snapshot during recording:
```csharp  
            Stream stream = File.Create(snapshotPath); 
            _rec.Snapshot(stream );
            //or directly to a file path
            _rec.Snapshot(snapshotPath);
```
### Subscribe to frame data event:
         //You can also subscribe to this event on recording sources, for individual previews.
        _rec.OnFrameRecorded += Rec_OnFrameRecorded;
        
        private void Rec_OnFrameRecorded(object sender, FrameRecordedEventArgs e)
        {
            FrameBitmapData bitmapData = e.BitmapData;
            //This is null if OutputOptions::IsVideoFramePreviewEnabled is not true
            if (bitmapData != null)
            {
                Dispatcher.BeginInvoke(DispatcherPriority.Normal, (Action)(() =>
                {
                    //For example this is how you can write the data to a WriteableBitmap.
                    WriteableBitmap RecordingPreviewBitmap = new WriteableBitmap(bitmapData.Width, bitmapData.Height, 96, 96, PixelFormats.Bgra32, null);
                    RecordingPreviewBitmap.WritePixels(new Int32Rect(0, 0, bitmapData.Width, bitmapData.Height), bitmapData.Data, bitmapData.Length, Math.Abs(bitmapData.Stride));
                }));
            }
            int frameNumber = e.FrameNumber;
            long timestamp = e.Timestamp;
        }
### Subscribe to audio packet event:        
        _rec.OnAudioPacketRecorded += Rec_OnAudioPacketRecorded;

        private void Rec_OnAudioPacketRecorded(object sender, AudioDataRecordedEventArgs args)
        {
            Dispatcher.BeginInvoke(DispatcherPriority.Normal, (Action)(() =>
            {
                AudioPacketData packet = args.AudioData;
                if (packet != null)
                {
                    //Data for individual audio sources
                    var sources = packet.Sources;
                    //This is null if AudioOptions::IsAudioPacketPreviewEnabled is not true.
                    if (packet.Data != null)
                    {
                        //packet.Data contains PCM encoded audio at 16 bit, 48khz.
                    }
                    MasterGain = packet.Gain;

                }
            }));
        }
## Change the options with RecorderOptions:

```csharp
            //These options must be set before starting the recording, and cannot be modified while recording.
            RecorderOptions options = new RecorderOptions
            {
                SourceOptions = new SourceOptions
                {
                    //Populate and pass a list of recordingsources.
                    RecordingSources = new List<RecordingSourceBase>()
                },
                OutputOptions = new OutputOptions
                {
                    RecorderMode = RecorderMode.Video,
                    //This sets a custom size of the video output, in pixels.
                    OutputFrameSize = new ScreenSize(1920, 1080),
                    //Stretch controls how the resizing is done, if the new aspect ratio differs.
                    Stretch = StretchMode.Uniform,
                    //SourceRect allows you to crop the output.
                    SourceRect = new ScreenRect(100, 100, 500, 500)
                },
                AudioOptions = new AudioOptions
                {
                    //Pass a list of audio sources
                    AudioSources = { LoopbackAudioSource.Default, CaptureAudioSource.Default },
                    Bitrate = AudioBitrate.bitrate_128kbps,
                    Channels = AudioChannels.Stereo,
                    IsAudioEnabled = true,
                },
                VideoEncoderOptions = new VideoEncoderOptions
                {
                    Bitrate = 8000 * 1000,
                    Framerate = 60,
                    IsFixedFramerate = true,
                    //Currently supported are H264VideoEncoder and H265VideoEncoder
                    Encoder = new H264VideoEncoder
                    {
                        BitrateMode = H264BitrateControlMode.CBR,
                        EncoderProfile = H264Profile.Main,
                    },
                    //Fragmented Mp4 allows playback to start at arbitrary positions inside a video stream,
                    //instead of requiring to read the headers at the start of the stream.
                    IsFragmentedMp4Enabled = true,
                    //If throttling is disabled, out of memory exceptions may eventually crash the program,
                    //depending on encoder settings and system specifications.
                    IsThrottlingDisabled = false,
                    //Hardware encoding is enabled by default.
                    IsHardwareEncodingEnabled = true,
                    //Low latency mode provides faster encoding, but can reduce quality.
                    IsLowLatencyEnabled = false,
                    //Fast start writes the mp4 header at the beginning of the file, to facilitate streaming.
                    IsMp4FastStartEnabled = false
                },
                MouseOptions = new MouseOptions
                {
                    //Displays a colored dot under the mouse cursor when the left mouse button is pressed.	
                    IsMouseClicksDetected = true,
                    MouseLeftClickDetectionColor = "#FFFF00",
                    MouseRightClickDetectionColor = "#FFFF00",
                    MouseClickDetectionRadius = 30,
                    MouseClickDetectionDuration = 100,
                    IsMousePointerEnabled = true,
                    /* Polling checks every millisecond if a mouse button is pressed.
                       Hook is more accurate, but may affect mouse performance as every mouse update must be processed.*/
                    MouseClickDetectionMode = MouseDetectionMode.Hook
                },
                OverlayOptions = new OverLayOptions
                {
                    //Populate and pass a list of recording overlays.
                    Overlays = new List<RecordingOverlayBase>()
                },
                SnapshotOptions = new SnapshotOptions
                {
                    //Take a snapshot of the video output at the given interval
                    SnapshotsWithVideo = false,
                    SnapshotsIntervalMillis = 1000,
                    SnapshotFormat = ImageFormat.PNG,
                    //Optional path to the directory to store snapshots in
                    //If not configured, snapshots are stored in the same folder as video output.
                    SnapshotsDirectory = ""
                },
                LogOptions = new LogOptions
                {
                    //This enabled logging in release builds.
                    IsLogEnabled = true,
                    //If this path is configured, logs are redirected to this file.
                    LogFilePath = "recorder.log",
                    LogSeverityLevel = ScreenRecorderLib.LogLevel.Debug
                }
            };

            Recorder rec = Recorder.CreateRecorder(options); 	    
```
## Change options during a recording with dynamic options:
Some options can be modified through GetDynamicOptionsBuilder() on the Recorder object with a recording in progress.
### This example changes the volume of the audio output to 0.
```csharp
            Recorder rec = Recorder.CreateRecorder();
            //start recording...
            rec.Record("MyVideo.mp4");
            rec.GetDynamicOptionsBuilder()
                    .SetDynamicAudioOptions(new DynamicAudioOptions { MasterVolume = 0 })
                    .Apply();
```
### This example changes the source of an overlay while recording.
```csharp
            RecorderOptions options = RecorderOptions.DefaultMainMonitor;
            var overlay = new ImageOverlay() { SourcePath = "MyImage.png" };
            options.OverlayOptions = new OverLayOptions
            {
                Overlays = new List<RecordingOverlayBase> { overlay }
            };
            Recorder rec = Recorder.CreateRecorder(options);
            //start recording....
            rec.Record("MyVideo.mp4");
            //At some point in the recording, you may want to change the source of the overlay to another picture
            overlay.SourcePath = "MyImage2.png";
            rec?.GetDynamicOptionsBuilder()
                .SetUpdatedOverlay(overlay)
                .Apply();
```
### This example changes the path of a display recording while recording.
```csharp
            var displaySource = new DisplayRecordingSource() { DeviceName = @"\\.\DISPLAY1" };
            RecorderOptions options = new RecorderOptions
            {
                SourceOptions = new SourceOptions
                {
                    RecordingSources = new List<RecordingSourceBase> { displaySource }
                }
            };

            Recorder rec = Recorder.CreateRecorder();
            //start recording....
            rec.Record("MyVideo.mp4");
            //At some point in the recording, you may want to change the recording source to another display
            displaySource.DeviceName = @"\\.\DISPLAY2";
            rec?.GetDynamicOptionsBuilder()
                .SetUpdatedRecordingSource(displaySource)
                .Apply();
```
## Select audio device to record:
```csharp
            var audioInputDevices = Recorder.GetSystemAudioCaptureDevices();
            var audioOutputDevices = Recorder.GetSystemAudioLoopbackDevices();
            var windowProcesses = Recorder.GetWindows();
            var AudioOptions = new AudioOptions
                {
                    IsAudioEnabled = true,
                    AudioSources = new List<AudioSourceBase>
                    {
                        audioInputDevices.First(x => x.IsDefaultDevice),
                        audioOutputDevices.First(x=>x.IsDefaultDevice),
                        new ProcessAudioSource(windowProcesses.First().Pid.GetValueOrDefault(0))
                    }
                };
            //If only using the system default devices, the static convenience properties can be used
            var AudioOptions = new AudioOptions
                {
                    IsAudioEnabled = true,
                    AudioSources = {LoopbackAudioSource.Default, CaptureAudioSource.Default}
                };

```

The audio gain can be set using the volume options per source. By default, all sources are mixed together at 100%, which is configured as 1.0:
```csharp
            var audioSource = LoopbackAudioSource.Default;
            audioSource.Volume = 0.5;
    
```

## Select source to record:
This example shows how to add one or several monitors to record.
### Monitors
```csharp
            var sources = new List<RecordingSourceBase>();
            //You can add main monitor by a static MainMonitor property
            var monitor1 = new DisplayRecordingSource(DisplayRecordingSource.MainMonitor);
            //Or any monitor by device name
            var monitor2 = new DisplayRecordingSource(@"\\.\DISPLAY2");
            sources.Add(monitor1);
            sources.Add(monitor2);
            //Or you can all system monitors with the static Recorder.GetDisplays() function.
            sources.AddRange(Recorder.GetDisplays());
            RecorderOptions options = new RecorderOptions
            {
                SourceOptions = new SourceOptions
                {
                    RecordingSources = sources
                }
            };
```
### Windows
```csharp
            var sources = new List<RecordingSourceBase>();
            //To get a list of recordable windows on the system, you can use the static Recorder.GetWindows() function.
            var allRecordableWindows = Recorder.GetWindows();
            sources.Add(allRecordableWindows.FirstOrDefault());
            //Or any window by passing the window handle
            IntPtr windowHandle = GetWindowHandleFromTheWindowToRecord();
            sources.Add(new WindowRecordingSource(windowHandle));
```
### Cameras
```csharp
            var sources = new List<RecordingSourceBase>();
            //To get a list of recordable cameras and other video inputs on the system, you can use the static Recorder.GetSystemVideoCaptureDevices() function.
            var allRecordableCameras = Recorder.GetSystemVideoCaptureDevices();
	    var cameraSource = allRecordableCameras.FirstOrDefault();
            //Or any input by passing the device name
            cameraSource = new VideoCaptureRecordingSource(@"\\?\my_cameras_device_path");
	    sources.Add(cameraSource);
```
Cameras with several available capture formats, resolution, framerate, etc. can be configured by querying the static Recorder.GetSupportedVideoCaptureFormatsForDevice function.
If no format is specified, the camera default will be used.
```csharp
	    var availableFormats = Recorder.GetSupportedVideoCaptureFormatsForDevice(cameraSource.DeviceName);
	    cameraSource.CaptureFormat = availableFormats.FirstOrDefault();
```
### Videos and images
```csharp
            var sources = new List<RecordingSourceBase>();
            sources.Add(new VideoRecordingSource(@"c:\MyVideo.mp4"));
            sources.Add(new ImageRecordingSource(@"c:\MyImage.jpeg"));
            sources.Add(new ImageRecordingSource(@"c:\MyAnimatedImage.gif"));
```
### Source properties
```csharp
            RecordingSourceBase source;
            source.IsVideoCaptureEnabled = true;
            //The anchor point of this source in the output canvas. This is used when the source does not exactly fill the output canvas.
            source.AnchorPoint = Anchor.TopLeft;
            //Override the size of this output
            source.OutputSize = new ScreenSize(1920, 1080);
            //Crops the source from the given rectangle.
            source.SourceRect = new ScreenRect(100, 100, 500, 500);
            //Offsets the source by the given amount on the output canvas
            source.Position = new ScreenPoint(100, 100);
            //How the source stretches when resized.
            source.Stretch = StretchMode.Uniform;
```

## Add overlays to recording:
```csharp
            //Here is a list of all supported overlay types and their properties.
            //Overlays have an offset property that is the overlay position relative to the anchor point.
            var overlays = new List<RecordingOverlayBase>();
            overlays.Add(new VideoCaptureOverlay
            {
                AnchorPoint = Anchor.TopLeft,
                Offset = new ScreenSize(100, 100),
                Size = new ScreenSize(0, 250),
                DeviceName = @"\\?\my_camera_device_name" //or null for system default camera
            });
            overlays.Add(new VideoOverlay
            {
                AnchorPoint = Anchor.TopRight,
                SourcePath = @"MyVideo.mp4",
                Offset = new ScreenSize(50, 50),
                Size = new ScreenSize(0, 200)
            });
            overlays.Add(new ImageOverlay()
            {
                AnchorPoint = Anchor.Center,
                SourcePath = @"MyImage.gif",
                Offset = new ScreenSize(0, 0),
                Size = new ScreenSize(0, 300),
                Stretch = StretchMode.Fill
            });
            overlays.Add(new DisplayOverlay()
            {
                AnchorPoint = Anchor.TopLeft,
                Offset = new ScreenSize(400, 100),
                Size = new ScreenSize(300, 0)
            });
            overlays.Add(new WindowOverlay()
            {
                AnchorPoint = Anchor.BottomRight,
                Offset = new ScreenSize(100, 100),
                Size = new ScreenSize(300, 0)
            });
```