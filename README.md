# Hit88888-AI-Based-Brain-Tumor-and-Alzheimer-s-Detection
# Brain MRI AI - project folder

From this folder (`project`):

```powershell
python app\demo.py
```

Or:

```powershell
.\scripts\START_DEMO.ps1
```

From the parent `Final Assignment` folder:

```powershell
.\RUN_DEMO.ps1
```

Open **http://127.0.0.1:7860** in your browser.

## What you need for the demo

| Path | Required |
|------|----------|
| `app/demo.py` | Yes - Gradio UI |
| `src/config.py` | Yes - paths and class names |
| `brain_mri_models/*/model.keras` | Yes - trained weights |

## Optional - retrain models

Requires `data/processed/` (train/val/test folders).

```powershell
python src\train.py --task all
```

Or optional v2 trainers:

```powershell
.\scripts\RUN_ALZHEIMER_V2.ps1
.\scripts\RUN_BRAIN_TUMOR_V2.ps1
```

```requirements
tensorflow>=2.15.0
gradio>=4.0.0
Pillow>=10.0.0
numpy>=1.24.0
scikit-learn>=1.3.0
matplotlib>=3.8.0
seaborn>=0.13.0
python-docx>=1.1.0
```
