# Detection Colab Notebook - Flow Diagram

## Execution Flow in Google Colab

```
┌─────────────────────────────────────────────────────────┐
│  Step 1: Setup Google Colab Environment                │
│  ✓ Detect if running in Colab                          │
│  ✓ Mount Google Drive                                  │
│  ✓ Set WORK_DIR to /content/drive or /content          │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  Step 2: Display Runtime & GPU Information              │
│  ✓ Show Python version                                 │
│  ✓ Show PyTorch version                                │
│  ✓ Show CUDA availability                              │
│  ✓ Show GPU memory (if available)                       │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  Step 3: Install Required Packages                      │
│  ✓ Install torch, torchvision                           │
│  ✓ Install tqdm, matplotlib, scikit-learn              │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  Step 3b: Download Kaggle Dataset ⭐ NEW               │
│  ✓ Install opendatasets                                │
│  ✓ Download fruits-classification from Kaggle          │
│  ✓ Auto-authenticate if needed                         │
│  ✓ Extract to /content/fruits-classification           │
│  ✓ Update WORK_DIR path                                │
│                                                         │
│  NOTE: If running locally, skips this step            │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  Step 4: Import Libraries                               │
│  ✓ Import PyTorch, torchvision, PIL, etc               │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  Step 5: Configuration & Paths                          │
│  ✓ Detect Kaggle vs local dataset                      │
│  ✓ Set ROOT_DIR                                        │
│  ✓ Set TRAIN_IMG, TRAIN_TXT paths                      │
│  ✓ Set VALID_IMG, VALID_TXT paths                      │
│  ✓ Validate paths exist                                │
│  ✓ Set hyperparameters (BATCH_SIZE, EPOCHS, etc)       │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  Step 5b: Auto-Detect Dataset Structure ⭐ NEW        │
│  ✓ Call find_dataset_paths(ROOT_DIR)                   │
│  ✓ Search for train/test directories                   │
│  ✓ Search for annotation directories                   │
│  ✓ Handle nested structures (labels inside train)      │
│  ✓ Update TRAIN_IMG, VALID_IMG if needed               │
│  ✓ Print status: ✅ or ⚠️ for each path               │
│                                                         │
│  OUTPUT: Shows which paths were found/missing          │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  Step 6: Data Parsing Functions                         │
│  ✓ Define create_annotation_index()                    │
│  ✓ Define parse_dataset()                              │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  Step 7: Dataset Class                                  │
│  ✓ Define FruitDataset class                           │
│  ✓ Define collate_fn for DataLoaders                   │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  Step 8: Model Definitions                              │
│  ✓ Define get_model() function                         │
│  ✓ Support: Faster R-CNN, RetinaNet, SSD               │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  Step 9: Training & Evaluation Functions                │
│  ✓ Define train_one_epoch()                            │
│  ✓ Define evaluate_model()                             │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  Step 10: Load Data                                     │
│  ✓ Parse training dataset                              │
│  ✓ Parse validation dataset                            │
│  ✓ Create DataLoaders with batch_size=4                │
│  ✓ Show number of images/batches                       │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  Step 11: Train Models ⭐ MAIN TRAINING               │
│  ┌────────────────────────────────────────────┐        │
│  │ For each model (Faster R-CNN, RetinaNet, │       │
│  │         SSD):                            │       │
│  │  ├─ Load pretrained model                 │       │
│  │  ├─ Adjust learning rate                 │       │
│  │  └─ For each epoch (NUM_EPOCHS times):   │       │
│  │      ├─ train_one_epoch()                 │       │
│  │      └─ Show loss                         │       │
│  │  ├─ Evaluate model                        │       │
│  │  └─ Store results in trained_models dict │       │
│  └────────────────────────────────────────────┘        │
│                                                         │
│  OUTPUT: Trained model objects stored in memory        │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  Step 12: Comparison & Results                          │
│  ✓ Create comparison table                             │
│  ✓ Show mAP, Precision, Recall, IoU for each model     │
│  ✓ Show inference time                                 │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  Step 13: Visualization                                 │
│  ✓ Display Ground Truth vs Predictions                 │
│  ✓ Side-by-side comparison of all models               │
│  ✓ Show bounding boxes with confidence scores          │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  Step 14: Save Models (Optional)                        │
│  ✓ Save model weights to Google Drive                  │
│  ✓ Save as: {model_name}_colab.pth                     │
└─────────────────────────────────────────────────────────┘
```

## Key Decision Points

### After Step 3b (Dataset Download):
```
Is IN_COLAB == True?
├─ YES: Download from Kaggle → Continue
└─ NO:  Skip download, use local paths → Continue
```

### After Step 5b (Path Detection):
```
Were paths found?
├─ YES: ✅ Continue with training
└─ NO:  ⚠️ Show available directories
        (May need manual path adjustment)
```

## Data Flow

```
                    ┌──────────────────┐
                    │   Kaggle Dataset │
                    │ (Step 3b Download)
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │  /content/fruits │
                    │ -classification  │
                    └────────┬─────────┘
                             │
                    ┌────────▼────────┐
                    │ Step 5b Auto-   │
                    │ Detection       │
                    └────────┬────────┘
                             │
                ┌────────────┴────────────┐
                │                        │
                ▼                        ▼
        TRAIN_IMG, TRAIN_TXT    VALID_IMG, VALID_TXT
                │                        │
                └────────────┬───────────┘
                             │
                    ┌────────▼─────────┐
                    │  FruitDataset    │
                    │  (Step 7 class)  │
                    └────────┬─────────┘
                             │
                    ┌────────▼─────────┐
                    │  DataLoaders     │
                    │  (Step 10)       │
                    └────────┬─────────┘
                             │
                    ┌────────▼──────────┐
                    │  Training Loop    │
                    │  (Step 11)        │
                    └────────┬──────────┘
                             │
                    ┌────────▼──────────┐
                    │  Trained Models   │
                    │  + Results        │
                    └────────┬──────────┘
                             │
                    ┌────────▼──────────┐
                    │  Visualization &  │
                    │  Save (Step 13-14)│
                    └───────────────────┘
```

## Error Recovery Flow

```
Dataset Issue?
    │
    ├─→ Step 3b Check:
    │   ├─ Did download complete?
    │   ├─ Check /content for folder
    │   └─ Manual download via Kaggle API if needed
    │
    └─→ Step 5b Diagnosis:
        ├─ Shows ⚠️ for missing paths
        ├─ Lists available directories
        └─ User can:
            ├─ Verify dataset structure
            ├─ Check file permissions
            ├─ Reinstall/re-download
            └─ Manually set paths if needed
```

---

**This diagram shows the complete flow from setup through model saving.**
