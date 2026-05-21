# Step-by-Step: Using Detection Colab Notebook

## Prerequisites
- Google Account (for Colab)
- Kaggle Account (free, for dataset download)
- Internet connection

## Getting Started

### 1. Prepare Your Kaggle Credentials (Optional but Recommended)
If you want automatic Kaggle authentication:

1. Visit: https://www.kaggle.com/account/api
2. Click "Create New Token"
3. Download `kaggle.json`
4. Keep it safe (you'll paste it in Colab if needed)

### 2. Open Notebook in Google Colab

**Option A: Direct Link (if uploaded to GitHub)**
```
Go to: https://colab.research.google.com/github/[your-repo]/detection_colab.ipynb
```

**Option B: Upload from your computer**
1. Go to: https://colab.research.google.com
2. Click: "File" → "Upload notebook"
3. Select: `detection_colab.ipynb`
4. Click: "Open"

**Option C: From Google Drive**
1. Upload `detection_colab.ipynb` to Google Drive
2. Right-click → "Open with" → "Google Colaboratory"

### 3. Verify GPU is Enabled (Recommended)

1. Click: "Runtime" menu (top right)
2. Click: "Change runtime type"
3. Select:
   - Runtime type: Python 3
   - Hardware accelerator: GPU (T4 or better)
4. Click: "Save"

⚠️ GPU is optional but makes training 10x faster

### 4. Run Step 1: Setup Google Colab Environment

Cell 1 code:
```python
import sys
IN_COLAB = 'google.colab' in sys.modules

if IN_COLAB:
    print("✅ Running in Google Colab")
    from google.colab import drive
    drive.mount('/content/drive')
    WORK_DIR = '/content/drive/MyDrive/PMA_AAI'
else:
    print("⚠️ Not in Colab. Using local paths.")
    WORK_DIR = r'C:\Users\joshu\Desktop\PMA_AAI'
```

**What it does:**
- Detects Colab environment
- Mounts your Google Drive
- Sets working directory

**Expected output:**
```
✅ Running in Google Colab
Mounted at /content/drive
Working Directory: /content/drive/MyDrive/PMA_AAI
```

**If mounted to different location:**
- Adjust `WORK_DIR` path as needed

### 5. Run Step 2: Display Runtime Information

Shows:
- ✅ Python version
- ✅ CUDA/GPU availability
- ✅ GPU model and memory
- ✅ Device to use (cuda or cpu)

**Expected output:**
```
==================================================
SYSTEM INFORMATION
==================================================
OS: Linux 5.15.x
Python: 3.10.x
PyTorch: 2.0.x
CUDA Available: True
CUDA Version: 12.0
GPU: Tesla T4
GPU Memory: 16.00 GB

Using Device: cuda
==================================================
```

### 6. Run Step 3: Install Required Packages

Installs in Colab:
- tqdm (progress bars)
- matplotlib (visualization)
- scikit-learn (metrics)

Skips locally (assumes already installed)

**Expected output:**
```
Installing additional packages for Colab...
✅ Packages installed
```

### 7. ⭐ Run Step 3b: Download Kaggle Dataset

**THIS IS THE NEW AUTOMATED STEP!**

What happens:
1. Installs `opendatasets`
2. Starts downloading from Kaggle
3. May prompt: "Your browser is being used by another process..."
   - Copy the authentication URL
   - Paste in browser
   - Return to see dataset size
   - Type 'y' to confirm download
4. Dataset extracts to `/content/fruits-classification`

**⏱️ Time needed:** 5-10 minutes (depends on internet speed)

**Expected output:**
```
Installing opendatasets for Kaggle download...
Downloading Kaggle dataset...
[Progress bar showing download]
✅ Dataset downloaded to /content/fruits-classification
```

**If you skip this:**
- Notebook will look for local Fruits-Classification folder
- Falls back automatically

### 8. Run Step 4: Import Libraries

Loads all required:
- PyTorch, torchvision
- PIL (image processing)
- matplotlib (plotting)
- etc.

**Expected output:**
```
✅ All libraries imported successfully
```

### 9. Run Step 5: Configuration & Paths

Sets up:
- Dataset paths (TRAIN_IMG, TRAIN_TXT, etc.)
- Hyperparameters (BATCH_SIZE, NUM_EPOCHS)
- Model parameters (IMG_SIZE, LEARNING_RATE)

**Shows:**
```
Checking dataset paths...
ROOT_DIR exists: True
TRAIN_IMG exists: True
VALID_IMG exists: True

Training Images: /content/fruits-classification/train
Training Annotations: /content/fruits-classification/annotations
Validation Images: /content/fruits-classification/test
Validation Annotations: /content/fruits-classification/annotations_test

Num Classes: 3
Batch Size: 4
Epochs: 3
Device: cuda
```

### 10. ⭐ Run Step 5b: Auto-Detect Dataset Structure

**THE SECOND NEW AUTOMATED STEP!**

Function searches for:
1. train/ and test/ directories
2. Annotation directories (txt files)
3. Nested structures (labels inside folders)

**Shows detailed output:**
```
Found directories in /content/fruits-classification:
  - train
  - test
  - annotations
  - annotations_test

✅ Train images: /content/fruits-classification/train
✅ Train annotations: /content/fruits-classification/annotations
✅ Test images: /content/fruits-classification/test
✅ Test annotations: /content/fruits-classification/annotations_test
```

If paths NOT found, shows:
```
⚠️ WARNING: Train images not found at /content/fruits-classification/train
Available directories:
  - data
  - images
  - labels
```

Then you can manually adjust paths.

### 11. Run Steps 6-10: Setup Data

These define functions and load data:
- Step 6: Parsing functions
- Step 7: Dataset class
- Step 8: Model definitions
- Step 9: Training functions
- Step 10: Load datasets into memory

**Expected output from Step 10:**
```
Parsing training dataset...
Parsing validation dataset...

✅ Dataset loaded:
   Training images: 250
   Validation images: 100
   Train batches: 63
   Test batches: 25
```

### 12. ⭐ Run Step 11: Train Models

**MAIN TRAINING STEP**

Trains 3 detection models:
1. Faster R-CNN (slower, more accurate)
2. RetinaNet (medium speed/accuracy)
3. SSD (faster, less accurate)

**Shows during training:**
```
==================================================
Training: FASTER_RCNN
==================================================
Loading Model: faster_rcnn...

Progress: [████████████────────────────────] 25%

Epoch 1/3 | Loss: 2.3456
Epoch 2/3 | Loss: 1.8234
Epoch 3/3 | Loss: 1.5678

Evaluating faster_rcnn...
Results:
  Avg Detections: 12.45
  Inference Time: 0.0234s

==================================================
Training: RETINANET
==================================================
...
```

**⏱️ Time needed:** 
- With GPU: 30-45 minutes (3 models, 3 epochs each)
- Without GPU: 4-6 hours
- Reduce epochs to 1 for quick test

### 13. Run Step 12: Comparison & Results

Shows comparison table:
```
============================================================
FINAL COMPARISON
============================================================
Model               | Avg Detections   | Inference (s)
────────────────────────────────────────────────────────────
faster_rcnn         | 12.45            | 0.0234
retinanet           | 10.23            | 0.0156
ssd                 | 11.67            | 0.0089
```

### 14. Run Step 13: Visualization

Displays side-by-side:
- **Column 1:** Ground Truth (green boxes)
- **Column 2-4:** Model predictions (red/orange boxes)
- Confidence scores for each detection

Shows 3 random test images with all models' predictions

### 15. Run Step 14: Save Models (Optional)

Saves trained model weights:
- `faster_rcnn_colab.pth` (20 MB)
- `retinanet_colab.pth` (18 MB)
- `ssd_colab.pth` (12 MB)

Saves to Google Drive: `/models/` directory

## Download Results

After training completes:

### Download Models:
1. Click "Files" icon (left sidebar)
2. Navigate to: `drive/MyDrive/PMA_AAI/models/`
3. Right-click each `.pth` file
4. Select "Download"

### Download All Results:
1. Click "Files" icon
2. Right-click `PMA_AAI` folder
3. Select "Download" (creates ZIP)

## Common Customizations

### Increase Training Time:
In Step 5, change:
```python
NUM_EPOCHS = 20  # Instead of 3 (for better accuracy)
```
⏱️ Takes 3-4 hours with GPU

### Use Different Batch Size:
```python
BATCH_SIZE = 8   # Larger = faster but uses more memory
                 # Smaller = slower but saves memory
```

### Adjust Image Size:
```python
IMG_SIZE = 224   # Smaller = faster training
IMG_SIZE = 640   # Larger = better accuracy but slower
```

### Use Different Learning Rate:
```python
LEARNING_RATE = 0.001  # Slower convergence, more stable
LEARNING_RATE = 0.01   # Faster convergence, may diverge
```

## Troubleshooting During Training

### "CUDA out of memory"
1. Reduce BATCH_SIZE to 2
2. Reduce NUM_EPOCHS to 1 (test only)
3. Reduce IMG_SIZE to 224
4. Run: `torch.cuda.empty_cache()`
5. Restart runtime: Runtime > Restart runtime

### "No images found"
1. Check Step 5b output
2. Manually verify: `os.listdir('/content')`
3. Dataset may need time to extract
4. Try re-downloading if Step 3b failed

### Training is very slow
1. Verify GPU is enabled: Check Step 2 output
2. If "cuda: False", change runtime type to GPU
3. Monitor GPU usage: `nvidia-smi` (in new cell)

### Models not saving
1. Check Google Drive is mounted (Step 1)
2. Create `/models` folder manually if needed
3. Verify you have drive write permissions

## After Training

### Use Models Locally:

Save and download the `.pth` files, then:

```python
import torch
from detection_colab import get_model

# Load trained model
model = get_model("faster_rcnn", num_classes=3)
model.load_state_dict(torch.load('faster_rcnn_colab.pth'))
model.eval()

# Use for inference
with torch.no_grad():
    predictions = model([image_tensor])
```

### Fine-tune on Custom Data:
Simply re-run training with your own dataset in the same format.

## Useful Commands

```python
# Check GPU status
import torch
print(f"GPU Available: {torch.cuda.is_available()}")
print(f"Current GPU: {torch.cuda.current_device()}")
print(f"GPU Memory: {torch.cuda.get_device_properties(0).total_memory / 1e9} GB")

# Clear GPU memory
torch.cuda.empty_cache()

# Check dataset structure
import os
for root, dirs, files in os.walk('/content/fruits-classification'):
    level = root.replace('/content/fruits-classification', '').count(os.sep)
    indent = ' ' * 2 * level
    print(f'{indent}{os.path.basename(root)}/')
    subindent = ' ' * 2 * (level + 1)
    print(f'{subindent}({len(files)} files, {len(dirs)} dirs)')
    if level >= 2:  # Limit depth
        break
```

---

**You're all set! Start with Step 1 and follow through to Step 15.**

**Questions? Check the COLAB_SETUP_GUIDE.md for detailed troubleshooting.**
