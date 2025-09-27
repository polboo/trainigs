# Lesson 1: Image Encoding - Practical Exercises

## Exercise 1: Basic Video Compression Analysis
**Objective**: Analyze the impact of different compression settings

### Task:
1. **Download a sample video** (or use an existing video file)
2. **Check original file size and properties**:
```bash
# Analyze original video
ffprobe -v quiet -print_format json -show_format -show_streams input.mp4
```

3. **Create compressed versions** with different settings:
```bash
# H.264 compression with different quality levels
ffmpeg -i input.mp4 -c:v libx264 -crf 18 -c:a copy h264_high.mp4
ffmpeg -i input.mp4 -c:v libx264 -crf 28 -c:a copy h264_medium.mp4
ffmpeg -i input.mp4 -c:v libx264 -crf 35 -c:a copy h264_low.mp4

# H.265 compression comparison
ffmpeg -i input.mp4 -c:v libx265 -crf 18 -c:a copy h265_high.mp4
ffmpeg -i input.mp4 -c:v libx265 -crf 28 -c:a copy h265_medium.mp4
ffmpeg -i input.mp4 -c:v libx265 -crf 35 -c:a copy h265_low.mp4
```

4. **Compare file sizes and analyze quality**:
```bash
# Get file sizes
ls -lh *.mp4

# Quality analysis with FFmpeg
ffmpeg -i h264_medium.mp4 -i h265_medium.mp4 \
       -lavfi "ssim;[0:v][1:v]psnr" -f null -
```

### Expected Results:
- H.265 files should be smaller than H.264 at same quality
- Lower CRF values = higher quality but larger files
- Document your findings about compression efficiency

---

## Exercise 2: Resolution and Bitrate Optimization
**Objective**: Understand the relationship between resolution, bitrate, and quality

### Task:
1. **Create different resolution versions**:
```bash
# Scale to different resolutions
ffmpeg -i input.mp4 -vf scale=1280:720 -c:a copy 720p.mp4
ffmpeg -i input.mp4 -vf scale=1920:1080 -c:a copy 1080p.mp4
ffmpeg -i input.mp4 -vf scale=3840:2160 -c:a copy 4k.mp4

# Two-pass encoding for optimal quality
ffmpeg -i input.mp4 -c:v libx264 -b:v 2000k -pass 1 -f null /dev/null
ffmpeg -i input.mp4 -c:v libx264 -b:v 2000k -pass 2 -c:a copy 1080p_2pass.mp4
```

2. **Test different bitrate settings**:
```bash
# Variable bitrate encoding
ffmpeg -i input.mp4 -c:v libx264 -b:v 1000k -maxrate 1500k \
       -bufsize 3000k -c:a copy vbr_1000.mp4

# Constant bitrate encoding
ffmpeg -i input.mp4 -c:v libx264 -b:v 2000k -minrate 2000k \
       -maxrate 2000k -c:a copy cbr_2000.mp4
```

3. **Analyze the results**:
```bash
# Create comparison report
for file in *.mp4; do
    echo "=== $file ==="
    ffprobe -v quiet -print_format json -show_format "$file" | \
    jq -r '.format | "\(.size / 1024 / 1024 | .2f) MB, \(.duration | .2f)s"'
done
```

### Questions to Answer:
- How does resolution affect file size?
- What's the difference between VBR and CBR?
- Which encoding method gives best quality/size ratio?

---

## Exercise 3: Advanced Compression Techniques
**Objective**: Apply advanced compression features

### Task:
1. **Implement two-pass encoding** for optimal quality:
```bash
# Two-pass encoding with H.265
ffmpeg -i input.mp4 -c:v libx265 -b:v 2000k -pass 1 \
       -f null /dev/null && \
ffmpeg -i input.mp4 -c:v libx265 -b:v 2000k -pass 2 \
       -c:a copy optimized_h265.mp4
```

2. **Use preset optimization**:
```bash
# Compare encoding presets
ffmpeg -i input.mp4 -c:v libx264 -preset ultrafast -c:a copy fast.mp4
ffmpeg -i input.mp4 -c:v libx264 -preset veryslow -c:a copy slow.mp4

# Check encoding time and quality difference
time ffmpeg -i input.mp4 -c:v libx264 -preset ultrafast -c:a copy fast.mp4
time ffmpeg -i input.mp4 -c:v libx264 -preset veryslow -c:a copy slow.mp4
```

3. **Implement adaptive quantization**:
```bash
# Enable adaptive quantization
ffmpeg -i input.mp4 -c:v libx264 -crf 28 -aq-mode 3 \
       -c:a copy adaptive_q.mp4
```

### Analysis:
- Compare encoding speed vs. compression efficiency
- Document the impact of different presets
- Evaluate quality improvements from adaptive quantization

---

## Exercise 4: Container Format Optimization
**Objective**: Understand container format impact on streaming

### Task:
1. **Compare different container formats**:
```bash
# Convert to different containers
ffmpeg -i input.mp4 -c copy -movflags +faststart mp4_faststart.mp4
ffmpeg -i input.mp4 -c copy output.webm
ffmpeg -i input.mp4 -c copy output.mkv

# Fragmented MP4 for streaming
ffmpeg -i input.mp4 -c copy -movflags frag_keyframe+empty_moov \
       -f mp4 fragmented.mp4
```

2. **Create HLS segments**:
```bash
# Generate HLS playlist
ffmpeg -i input.mp4 -c:v libx264 -c:a aac -hls_time 10 \
       -hls_list_size 0 -hls_segment_filename "segment_%03d.ts" \
       playlist.m3u8
```

3. **Analyze streaming readiness**:
```bash
# Check if files are ready for streaming
ffprobe -v quiet playlist.m3u8
ffprobe -v quiet fragmented.mp4
```

### Key Learning Points:
- **MP4 with faststart** is web-optimized
- **Fragmented MP4** enables low-latency streaming
- **HLS segments** allow adaptive bitrate streaming
- **Container choice** affects streaming performance

---

## Exercise 5: Quality Assessment Challenge
**Objective**: Develop skills in quality measurement

### Task:
1. **Create a quality assessment script**:
```bash
#!/bin/bash
# quality_assessment.sh

echo "Video Quality Assessment Report"
echo "==============================="

for file in "$@"; do
    echo -e "\nFile: $file"
    echo "Size: $(du -h "$file" | cut -f1)"

    # Get video metrics
    ffprobe -v quiet -select_streams v:0 -show_entries \
    stream=width,height,r_frame_rate,bit_rate,duration \
    -of csv=p=0 "$file"
done
```

2. **Compare original vs compressed**:
```bash
# Create comparison using SSIM
ffmpeg -i original.mp4 -i compressed.mp4 \
       -lavfi "ssim" -f null -
```

3. **Generate quality report**:
```bash
# Document your findings
echo "Quality Assessment Results:" > quality_report.md
echo "- Original size: $(du -h original.mp4 | cut -f1)" >> quality_report.md
echo "- Compressed size: $(du -h compressed.mp4 | cut -f1)" >> quality_report.md
echo "- Compression ratio: $(bc -l <<< "$(du -b original.mp4 | cut -f1) / $(du -b compressed.mp4 | cut -f1)")" >> quality_report.md
```

### Deliverables:
- Quality assessment script
- Compression comparison report
- Recommendations for optimal streaming settings

---

## Additional Resources:
- [FFmpeg Documentation](https://ffmpeg.org/documentation.html)
- [H.264 Standard Reference](https://www.itu.int/rec/T-REC-H.264)
- [H.265/HEVC Overview](https://www.itu.int/rec/T-REC-H.265)

## Tips for Success:
1. **Start with small files** for quick testing
2. **Document all settings** and results
3. **Compare visual quality** subjectively
4. **Test on different devices** when possible
5. **Consider network conditions** for streaming tests
