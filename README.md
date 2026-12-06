# MTech-thesis
underwater image enhancement
After analyzing the parameters that helps identify the certain conditions that occur in the underwater images through the uieb dataset lets see how we perform this metrics.
# PSNR and SSIM
import cv2

# Load original and enhanced images
original = cv2.imread("original.png")
compressed = cv2.imread("compressed.png")

# Calculate PSNR  (takes defaults to max pixel value R=255)
psnr_value = cv2.PSNR(original, compressed)
print(f"PSNR: {psnr_value:.2f} dB")

