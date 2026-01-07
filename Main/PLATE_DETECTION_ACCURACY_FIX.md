# License Plate Detection Accuracy Fix

## Problem
The plate detection system was giving random/incorrect results, detecting any text as license plates.

## Root Causes Identified

### 1. **OCR Confidence Threshold Too Low** (`util.py`)
- **Before**: Accepted text with `0.2` (20%) confidence
- **After**: Requires `0.5` (50%) confidence minimum
- This prevents random noise/artifacts from being detected as plates

### 2. **Emergency Fallback Too Lenient** (`util.py`)
- **Before**: Accepted results with `0.15` (15%) confidence
- **After**: Requires `0.4` (40%) confidence minimum
- Prevents low-quality detections from passing through

### 3. **Plate Length Validation Too Wide** (`util.py`)
- **Before**: Accepted 2-15 characters
- **After**: Requires 4-10 characters
- Standard license plates are typically 4-10 characters

### 4. **Unique Character Requirement** (`util.py`)
- **Before**: Required only 1 unique character
- **After**: Requires at least 3 unique characters
- Prevents "AAAA" or "1111" type false positives

### 5. **YOLO Detection Confidence** (`alpr.py`)
- **Added**: Explicit confidence threshold check (0.25 minimum)
- **Added**: Confidence logging for debugging
- Only processes plate regions with sufficient YOLO confidence

## Changes Made

### `Main/.venv/util.py`

**Line 198-201**: Increased OCR confidence threshold
```python
# OLD: conf > 0.2
# NEW: conf > 0.5
if len(cleaned_text) >= 4 and conf > 0.5:  # Increased threshold for better accuracy
    valid_texts.append((cleaned_text, conf))
```

**Line 239-242**: Stricter validation rules
```python
# OLD: >= 2 chars, >= 1 unique, allow up to 15 chars
# NEW: 4-10 chars, >= 3 unique characters
if (len(final_cleaned) >= 4 and len(final_cleaned) <= 10 and
    len(set(final_cleaned)) >= 3 and
    not re.match(r'^(.)\1{3,}', final_cleaned)):
```

**Line 250-254**: Increased emergency fallback threshold
```python
# OLD: best_confidence > 0.15, >= 2 chars
# NEW: best_confidence > 0.4, >= 4 chars, >= 3 unique
if best_result and best_confidence > 0.4:
    final_cleaned = re.sub(r'[^A-Z0-9]', '', best_result.upper())
    if len(final_cleaned) >= 4 and len(set(final_cleaned)) >= 3:
```

### `Main/.venv/alpr.py`

**Line 81**: Added confidence threshold parameter to YOLO detection
```python
def _run_local_detection(img, confidence_threshold=0.25):
```

**Line 89**: Pass confidence to YOLO model
```python
results = model(img, conf=confidence_threshold)
```

**Line 120-126**: Added confidence validation and logging
```python
# Additional confidence check
if best_conf < confidence_threshold:
    LOG.debug(f"Detection confidence too low: {best_conf:.2f}")
    return None

LOG.debug(f"Plate detection confidence: {best_conf:.2f}")
```

## Expected Results

### Before Fix:
- ✗ Random text detected as plates
- ✗ Low-quality/noisy detections accepted
- ✗ Single characters or very short strings treated as plates
- ✗ Background text confused with plates

### After Fix:
- ✓ Only high-confidence detections accepted
- ✓ Plates must be 4-10 characters long
- ✓ Plates must have at least 3 unique characters
- ✓ YOLO detection must be 25%+ confident
- ✓ OCR must be 50%+ confident (or 40%+ for fallback)

## Testing

To test the fixed system:

1. **Restart the application** to load the updated code:
   ```powershell
   cd C:\Users\ankri\Music\gatelessparking-main\Main\.venv
   .\Scripts\python.exe main.py
   ```

2. **Check the logs** for confidence scores:
   ```
   [INFO] Plate detection confidence: 0.45
   [INFO] OCR result: ABC1234 (confidence: 0.78)
   ```

3. **Test with clear plate images** - should detect correctly
4. **Test with blurry/noisy images** - should reject low-confidence detections

## Additional Recommendations

If you still see incorrect detections:

1. **Increase OCR threshold** in `util.py` line 198: Change `0.5` to `0.6` or `0.7`
2. **Increase YOLO threshold** in `alpr.py` line 174: Change `0.25` to `0.3` or `0.35`
3. **Disable fallback OCR** in `alpr.py` line 224: Comment out the entire fallback block
4. **Use a better-trained model**: Replace `best.pt` with a model specifically trained on your region's plates

## Environment Variables

You can also control these thresholds via environment variables (future enhancement):

```env
PLATE_MIN_LENGTH=4
PLATE_MAX_LENGTH=10
OCR_CONFIDENCE_THRESHOLD=0.5
YOLO_CONFIDENCE_THRESHOLD=0.25
PLATE_MIN_UNIQUE_CHARS=3
```

## Notes

- These changes prioritize **accuracy over recall** - better to miss some plates than detect random text
- If you need to detect shorter plates (e.g., motorcycles), reduce `MIN_LENGTH` to 3
- For very high accuracy in controlled environments, increase thresholds to 0.7+
- The voting system in `main.py` (line 1254) provides additional validation layer

## Files Modified

1. `Main/.venv/util.py` - OCR confidence and validation
2. `Main/.venv/alpr.py` - YOLO confidence threshold
3. `Main/PLATE_DETECTION_ACCURACY_FIX.md` - This documentation

## Rollback

To revert changes:
```bash
git checkout Main/.venv/util.py Main/.venv/alpr.py
```

Or manually restore these values:
- `util.py` line 198: `conf > 0.2`
- `util.py` line 240: `len(final_cleaned) >= 2 and len(final_cleaned) <= 15`
- `util.py` line 250: `best_confidence > 0.15`
- `alpr.py`: Remove `confidence_threshold` parameter





