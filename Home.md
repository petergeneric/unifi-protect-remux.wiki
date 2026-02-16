Ubiquiti mux standard audio/video streams along with their metadata into proprietary `ubv` files. This format is a series of records designed to be easily written sequentially. It allows recovery even if power is lost during recording while still providing affordances for forward/backward seeking and efficient jumping to point-in-time.

The format has evolved over time, with header bits used to signal the presence of extra optional fields - however the simple fundamental structure holds of a record format that lightly wraps standard Audio+Video essence streams.

Big endian used consistently throughout.

# History and Motivation

It is important for users to be able to access my Unifi Protect recordings as standard MP4 files. Personally, I found Ubiquiti's UI/API for this to be flaky (especially given the limited and highly contended IO environment on their NVRs). I also wanted to ensure that I can keep synchronous backups of my `.ubv` files to hardened storage that will survive even if the on-premises NVRs are destroyed or stolen - and in this case I need to be able to read the `.ubv` files from standard environments.

In the past Ubiquiti shipped a `ubnt_ubvinfo` tool to parse and display .ubv file structure. In 2020 I wrote a program that would parse the output of that tool, extracting the Audio and Video frame data and constructing an MP4. This had limitations, since Ubiquiti don't supply Linux x86 (or macOS Apple Silicon) releases, meaning that users needed to copy that tool from their NVR and then use qemu to run it under Linux x86.

Despite these limitations, my `remux` tool has helped several users (that I know of, and I assume others who have not reached out) recover footage from damaged/corrupted Protect systems that would otherwise have been irrecoverable due to the proprietary nature of the UBV format.


My previous technique relied on Ubiquiti continuing to freely provide `ubnt_ubvinfo`. Unfortunately, recent Protect releases appear to have stopped including this tool, which meant that in order to ensure continued compatibility I had to fully reverse engineer the file format (as opposed to my previous, more limited attempts to simply understand the payload encodings).


## Presumed good-will

Note, that while Ubiquiti have stopped actively providing this helpful tooling, they haven't shown any signs of adding active techniques to frustrate the ability for owners to freely access/read the video files their systems record. I would be very disappointed if they attempted this, given it would directly frustrate the ability for their users to recover essential footage from damaged/corrupt systems.


# Folder and Filename structure

UBV files are written to disk in a simple `video/yyyy/mm/dd/[camera mac]_[type1]_[type2]_[start utc millis].ubv` structure. They are created with size of 1.0GB and filled out over time.

Observed type1_type2 values:
 - 0_rotating: full-quality camera recordings
 - 2_rotating: 1fps low-quality (640x480) recording (not yet mapped, unsupported by `remux` tool)
 - 0_timelapse: generated timelapse file (not yet mapped, unsupported)
 - 2_timelapse: generated timelapse file (not yet mapped, unsupported)

# Record Structure

Physically, UBV files are a simple list of Records with the following structure:
```
+─────────────────+──────+────────────+──────+───────────+
│ HEADER          │ SIZE │ PAYLOAD    | PAD  │ BACK_SIZE │
│ variable length │ 4B   │ SIZE bytes | 0-3B │ 4B        │
+─────────────────+──────+────────────+──────+───────────+
```

Where:
 - `Header` is 12, 16, 20, 24, or 28 bytes long (must be parsed to identify length)
 - `Size` is the number of bytes of payload
 - `Payload` is some record-specific payload data (`Size` bytes long)
 - `Pad` bytes are inserted after `Payload` to re-align to 32 bit boundaries
 - `Back Size` is the size of `HEADER+SIZE+PAYLOAD+PAD`, and is presumably present to allow efficient reverse seeking through footage


# Partition
Logically, a file is a sequence of `Partition` (which appears to represent a recording session), where each Partition contains one or more of the following packets:
 - Clock Sync
 - Video frame (I or P frame, as expected B frames are not used)
 - Audio frame
 - Skip packet (for deleted content)

# Packet

## AV Packets
Audio and Video packets are most useful for our purposes. So far the following types have been observed:
1. H.264 (Track 7) - length-prefixed NALs
2. H.265 (HEVC) (Track 1003) - length-prefixed NALs
3. AV1 (Track 1004) - not observed in samples yet, will likely contain AV1 OBUs **SAMPLES WANTED**
4. AAC audio (Track 1000) - containing a single ADTS frame

## Clock Sync Packets (`0xDA7E`)
Partitions start with a Clock Sync packet; further clock sync packets are distributed throughout the partition. My working assumption is that they are inserted periodically, and at the point of any timecode discontinuity.

Clock-sync records map between a DTS value and a wall-clock time, expressed as 4 bytes UNIX timestamp, and 4 bytes nanosecond part.
`wall_clock_utc_millis = seconds_field * 1000 + (nanoseconds_field + 500000) / 1000000`


## Smart Event packets

Smart Event packets may be included throughout; these are assumed to be to do with AI detections. I've not mapped the payload structure yet, and this is not a high-priority since presumably anything contained within can be re-derived from analysing the AV stream.

## Seek Table

When finalised, partitions end with a sorted map of Wall-Clock time -> I-frame offset (for fast seeking)