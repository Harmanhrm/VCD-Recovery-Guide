# VCD Recovery Guide

**Recover family videos from old VCDs, CD-Rs, and DVDs using Linux.**

This guide focuses on the method that consistently works for damaged optical media.

## Supported Disc Types

This method works with:
- **VCD (Video CD)**: Commercial or home-burned video discs
- **CD-R/CD-RW**: Home-burned discs with VCD format
- **DVD**: Standard video DVDs
- **Mini-DVDs**: Small format discs from camcorders

Many family videos from the 2000s were burned onto CD-R or CD-RW discs in VCD format. This guide handles all these disc types using the same recovery method.

## Hardware Setup

**Built-in drive**: Most laptops have DVD/CD drives that work fine for recovery.

**External USB drive**: If your laptop lacks a drive, get a USB DVD/CD drive:
- Any USB 2.0 or 3.0 DVD drive works
- Shows up as `/dev/sr0` just like internal drives
- Often more reliable than old built-in drives

## The Recovery Method

### Step 1: Check Disc Recognition
```bash
# Insert disc and check if system sees it
lsblk

# Look for "sr0" line with size (529M, 3.9G, etc.)
```

### Step 2: Start Recovery
```bash
# Install VLC if needed
sudo apt install vlc

# Run the recovery
cvlc vcd:///dev/sr0 --intf dummy --verbose 2 --sout '#transcode{vcodec=h264,acodec=mp3}:std{access=file,mux=mp4,dst=/path/to/output/video.mp4}' vlc://quit
```

Replace `/path/to/output/video.mp4` with your desired save location.

### Step 3: Monitor Progress
```bash
# Watch file size grow
watch -n 5 'ls -lh /path/to/output/video.mp4'

# Check if process is running
ps aux | grep vlc
```

**Progress indicators:**
- **File growing**: Recovery working
- **File stuck**: Process may have stalled
- **No VLC process**: Either finished or stopped

## Success Indicators

### Recovery Working
```
[x264 encoder: frame I:104   Avg QP:23.52  size: 16075]
[mp4 mux debug: movie duration 936s]
```

### Handling Damage (Normal)
```
[vcd stream error: could not read block 36610 from disc]
[mpeg2video @ 0x...] ac-tex damaged at 10 3]
```
These errors are normal - VLC works around damaged sectors.

### Process Complete
File size stops growing and VLC process disappears. Test playback:
```bash
vlc /path/to/output/video.mp4
```

## Overnight Recovery

For discs that take hours to process:

### Prevent Sleep Mode
```bash
# Configure power management
sudo nano /etc/systemd/logind.conf

# Modify these lines:
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore

# Apply changes
sudo systemctl restart systemd-logind
```

### Run in Background Session
```bash
# Install screen
sudo apt install screen

# Start recovery session
screen -S recovery

# Run VLC command, then press Ctrl+A followed by D to detach
# Recovery continues even with lid closed

# Reconnect later:
screen -r recovery
```

## Alternative Methods

### Method 2: Direct File Access
If VCD method fails but disc mounts:
```bash
# Check mounted location
ls /media/$USER/

# Access video files directly
ls /media/$USER/DISC_NAME/mpegav/
cvlc /media/$USER/DISC_NAME/mpegav/avseq01.dat --intf dummy --verbose 2 --sout '#transcode{vcodec=h264,acodec=mp3}:std{access=file,mux=mp4,dst=/path/to/output/video.mp4}' vlc://quit
```

### Method 3: Multiple Video Segments
Some discs contain multiple video files:
```bash
# Process each segment
cvlc /media/$USER/DISC_NAME/mpegav/avseq01.dat [options]
cvlc /media/$USER/DISC_NAME/mpegav/avseq02.dat [options]
```

## Troubleshooting

### "Could not read TOCHDR"
Try DVD mode instead:
```bash
vlc dvd:///dev/sr0
```

### File Won't Play During Recovery
Normal behavior - MP4 files need complete processing to be playable. Wait for VLC to finish.

### Process Stalled
Check last file modification:
```bash
stat /path/to/output/video.mp4
```
If no changes for 30+ minutes, the readable portion may be complete.

## Quality Information

**Source**: VCD quality is 352x288 resolution (1990s standard)
**Output**: H.264 MP4 with modern compatibility
**Transcoding**: Minimal quality loss since source is already compressed

The output works on all modern devices and media servers.

## Time Expectations

**Good condition discs**: 15-30 minutes
**Damaged discs**: 1-6 hours
**Progress rate**: Depends on damage density

The process reads sectors sequentially, so speed varies based on disc condition.

## USB External Drives

External USB DVD drives work identically to internal drives:
- Plug in and wait for recognition
- Appears as `/dev/sr0` in commands
- Often more reliable than aging internal drives
- No driver installation needed on Linux

Popular models work well for recovery tasks.

## Final Setup

### Copy to Media Server
```bash
# Standard copy
cp /path/to/recovered/video.mp4 /destination/folder/

# Set permissions for media servers
sudo chown your-user:your-user /destination/folder/video.mp4
```

### Batch Processing
For multiple discs, process them sequentially to avoid drive conflicts and heat buildup.

The method works consistently across different disc types and damage levels. Most family video content from 2000s-era optical media can be successfully recovered using this approach.
