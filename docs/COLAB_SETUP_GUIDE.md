# Google Colab Setup Guide - Fruit Detection Notebook

## Overview
The `detection_colab.ipynb` notebook has been updated with automatic Kaggle dataset download support for Google Colab.

## Key Features Added

### 1. **Automatic Kaggle Dataset Download** (Step 3b)
- Uses `opendatasets` library for easy Kaggle dataset access
- Automatically downloads: https://www.kaggle.com/datasets/utkarshsaxenadn/fruits-classification
- Downloads to `/content` in Colab (automatically set up)

### 2. **Smart Path Detection** (Step 5b)
- Automatically detects train/test directories
- Finds annotation folders within dataset structure
- Adapts to different dataset layouts
- Provides clear feedback on found/missing directories

### 3. **Enhanced Configuration**
- Detects if running in Colab vs locally
- Sets appropriate working directories
- Validates path existence with warnings
- Lists available directories if paths are missing

## How to Use in Colab

### Step-by-Step:

1. **Open in Colab**
   - Go to Google Colab: https://colab.research.google.com
   - Click "Upload" and select `detection_colab.ipynb`
   - Or use: `File > Open Notebook > GitHub` and paste the URL

2. **Run Setup Cells** (in order)
   ```
   Step 1: Setup Google Colab Environment
   → Mounts Google Drive
   
   Step 2: Display Runtime & GPU Information
   → Shows GPU/CUDA availability
   
   Step 3: Install Required Packages
   → Installs PyTorch dependencies
   
   Step 3b: Download Kaggle Dataset ⭐ NEW
   → Automatically downloads the fruits dataset
   → May take 5-10 minutes depending on internet speed
   ```

3. **Continue with Data Loading & Training**
   ```
   Step 5: Configuration & Paths
   Step 5b: Auto-Detect Dataset Structure ⭐ NEW
   Step 6+: Load Data and Train Models
   ```

## Important Notes

### Authentication for Kaggle
- If you don't have Kaggle API credentials set up, `opendatasets` will prompt you to:
  - Visit: https://www.kaggle.com/account
  - Download your API credentials JSON file
  - Paste your username and key when prompted

### Memory Management
- Batch size set to 4 (smaller for Colab's RAM limits)
- Can adjust in Step 5 configuration if you have a better GPU
- Use `torch.cuda.empty_cache()` between models if memory issues occur

### Dataset Structure
The notebook auto-detects multiple possible structures:
```
Option 1: Kaggle Dataset Format
fruits-classification/
├── train/
├── test/
└── (possible subdirs with labels)

Option 2: Local Format
Fruits-Classification/
├── train/
├── test/
├── annotations/
└── annotations_test/
```

## Troubleshooting

### Issue: "No images found"
**Solution:**
1. Check Step 5b output - it shows what directories were found
2. Verify dataset downloaded correctly by running:
   ```python
   import os
   for root, dirs, files in os.walk('/content/fruits-classification'):
       print(f"{root}: {len(files)} files, {len(dirs)} dirs")
   ```

### Issue: Kaggle authentication fails
**Solution:**
1. Get API credentials from: https://www.kaggle.com/account/api
2. Upload the `kaggle.json` file to Colab
3. Or use: `!kaggle datasets download -d utkarshsaxenadn/fruits-classification`

### Issue: Out of memory errors
**Solution:**
1. Reduce BATCH_SIZE in Step 5 (try 2 instead of 4)
2. Reduce NUM_EPOCHS for testing
3. Clear GPU cache: `torch.cuda.empty_cache()`
4. Restart runtime and start fresh

### Issue: Slow training
**Solution:**
1. Enable GPU acceleration: Runtime > Change runtime type > GPU
2. Verify GPU is active in Step 2 output
3. Reduce IMG_SIZE if still slow (e.g., 224 instead of 320)

## Configuration Options

You can modify these in Step 5:

```python
BATCH_SIZE = 4          # Reduce for memory issues, increase for speed
NUM_EPOCHS = 3          # Increase for better accuracy
IMG_SIZE = 320          # Reduce for faster training
LEARNING_RATE = 0.005   # Adjust learning rate
```

## Files Generated

After training, the notebook saves:
- `faster_rcnn_colab.pth` - Faster R-CNN model weights
- `retinanet_colab.pth` - RetinaNet model weights
- `ssd_colab.pth` - SSD model weights

These are automatically saved to your Google Drive if running in Colab.

## Next Steps

1. **Increase Epochs**: Change `NUM_EPOCHS = 3` to `NUM_EPOCHS = 20+` for better accuracy
2. **Fine-tune**: Experiment with different `LEARNING_RATE` values
3. **Download Results**: Download trained models from Colab Files section
4. **Deploy**: Use saved models in your local environment

## Support

If you encounter issues:
1. Check the Step 5b output for path/directory information
2. Review error messages - they usually indicate missing files/paths
3. Verify dataset structure matches expected format
4. Check GPU availability in Step 2
