# MTech-thesis
underwater image enhancement
After analyzing the parameters that helps identify the certain conditions that occur in the underwater images through the uieb dataset lets see how we perform this metrics.
# PSNR and SSIM
import cv2

#Load original and enhanced images
original = cv2.imread("original.png")
compressed = cv2.imread("compressed.png")

#Calculate PSNR  (takes defaults to max pixel value R=255)
psnr_value = cv2.PSNR(original, compressed)
print(f"PSNR: {psnr_value:.2f} dB")

#Calculate SSIM
#Use channel_axis=-1 for RGB/BGR color images; omit it for 2D grayscale
score, diff_map = ssim(
    original,
    compressed,
    channel_axis=-1,  # Tells scikit-image the last axis is color channels
    data_range=255,  # Max pixel value (use 1.0 for normalized float images)
    full=True,  # Optional: returns the per-pixel similarity map
)

print(f"SSIM: {score:.4f}")
