# YOLO Model
Lightweight tools to run YOLO inference and optional evaluation (Ultralytics).
## Backend API
https://object-detection-project-iz9g.onrender.com/docs
## Quick start
1. Install deps:
   pip install -r requirements.txt -f https://download.pytorch.org/whl/cpu/torch_stable.html

2. Place trained weights:
   runs/detect/<train_folder>/weights/final.pt

3. Configure test dataset in yolo_params.yaml:
   test: "test"   # expects test/images and test/labels

4. Run inference:
   python predict.py

## Output
- Predicted images: predictions/images
- Predicted labels (YOLO .txt): predictions/labels
- Evaluation results (if test/labels present): printed and saved to runs/detect/val*

## Test labels format
Each label line: class_id x_center y_center width height (normalized 0..1)

## Notes
- Inference works without labels; evaluation (mAP/precision/recall) requires ground-truth labels.
- To increase recall, lower conf threshold; to improve mAP, train longer, add augmentation, or use a larger model.
