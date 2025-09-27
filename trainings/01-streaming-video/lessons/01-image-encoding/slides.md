# Lesson 1: Image Encoding Fundamentals

## Slide 1: Introduction to Video Compression
**Objective**: Understand why video compression is essential for streaming

### Key Concepts:
- **Raw video data** is enormous (uncompressed HD: ~1.5 Gbps)
- **Compression reduces file sizes** while maintaining acceptable quality
- **Lossy vs Lossless** compression trade-offs
- **Streaming requirements** demand efficient compression

### Basic Formula:
```
Uncompressed Data Rate = Width × Height × Color Depth × Frame Rate
```

**Example**: 1920×1080×24-bit×30fps = 1,492,992,000 bps ≈ 1.5 Gbps

---

## Slide 2: JPEG Compression Algorithm
**Objective**: Master the fundamentals of image compression

### JPEG Process:
1. **Color Space Conversion** (RGB → YCbCr)
2. **Downsampling** (4:2:0 chroma subsampling)
3. **DCT Transformation** (Discrete Cosine Transform)
4. **Quantization** (lossy step)
5. **Entropy Encoding** (Huffman coding)

### Code Example - Basic JPEG Structure:
```python
from PIL import Image
import numpy as np

# Load image
img = Image.open('input.jpg')

# Convert to YCbCr
ycbcr = img.convert('YCbCr')

# Downsample chroma channels
y, cb, cr = ycbcr.split()
cb = cb.resize((cb.width // 2, cb.height // 2))
cr = cr.resize((cr.width // 2, cr.height // 2))

# Save compressed version
img.save('compressed.jpg', quality=85, optimize=True)
```

---

## Slide 3: MPEG-4 and H.264 Standards
**Objective**: Compare modern video compression standards

### MPEG-4 Part 10 (H.264):
- **Block sizes**: 16×16 macroblocks, 4×4 sub-blocks
- **Motion compensation**: Quarter-pixel precision
- **Intra prediction**: 9 modes for 4×4 blocks
- **Entropy coding**: CAVLC or CABAC

### Key Improvements over MPEG-2:
- **50% better compression** at same quality
- **Network-friendly** features
- **Error resilience** tools

### Compression Comparison:
```
File Size Reduction:
MPEG-2 → H.264: ~50% smaller
H.264 → H.265: ~40% smaller
```

---

## Slide 4: H.265/HEVC Standard
**Objective**: Understand next-generation compression

### H.265 Improvements:
- **Larger blocks**: Up to 64×64 coding units
- **Better prediction**: 35 intra modes
- **Advanced motion compensation**: ¼ pixel precision
- **Parallel processing**: Tiles and wavefronts

### Encoding Example with FFmpeg:
```bash
# H.265 encoding example
ffmpeg -i input.mp4 -c:v libx265 -crf 28 \
       -preset medium -c:a aac -b:a 128k \
       output_h265.mp4
```

### Quality Settings (CRF):
- **18-22**: High quality (larger files)
- **23-28**: Standard quality (recommended)
- **29-32**: Low quality (smaller files)

---

## Slide 5: Resolution Standards and Quality
**Objective**: Master resolution concepts and quality metrics

### Resolution Standards:
| Resolution | Dimensions | Use Case |
|------------|------------|----------|
| HD Ready | 1280×720 | Basic streaming |
| Full HD | 1920×1080 | Standard quality |
| 4K UHD | 3840×2160 | Premium content |
| 8K UHD | 7680×4320 | Future applications |

### Quality Metrics:
- **PSNR** (Peak Signal-to-Noise Ratio)
- **SSIM** (Structural Similarity Index)
- **VMAF** (Video Multimethod Assessment Fusion)

### Bitrate Planning:
```
Recommended Bitrates:
- 720p: 2-3 Mbps
- 1080p: 4-6 Mbps
- 4K: 15-25 Mbps
```

---

## Visual Diagram: Compression Pipeline

```
Raw Video → Preprocessing → DCT → Quantization → Entropy Coding → Compressed Stream
    ↓           ↓            ↓        ↓              ↓                ↓
RGB→YCbCr  Motion Est.  Frequency  Quality      Huffman/RLE      Network Ready
           Prediction   Transform  Reduction      Coding
```

---

## Key Takeaways:
1. **Compression is essential** for efficient video streaming
2. **H.265 offers significant** improvements over H.264
3. **Quality vs Size** requires careful balance
4. **Resolution choice** impacts bandwidth requirements
5. **Modern codecs** enable better streaming experiences
