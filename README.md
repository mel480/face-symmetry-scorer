# Face Symmetry Scorer

A computer vision tool that analyzes facial symmetry from any photo using dlib's 68-point facial landmark detection.

## What it does
- Detects a face in any image automatically
- Maps 68 facial landmark points
- Calculates symmetry scores for eyes, eyebrows, jaw and mouth
- Produces an overall symmetry score with interpretation
- Outputs a visual chart with landmarks and score breakdown

## Example Output
![Result](symmetry_result.png)

## Symmetry Score Guide
| Score | Interpretation |
|---|---|
| 85-100 | Exceptionally Symmetric |
| 70-84 | Highly Symmetric |
| 55-69 | Average Symmetry |
| 40-54 | Below Average Symmetry |
| Below 40 | Low Symmetry |

## Tech Stack
- Python, OpenCV, dlib, numpy, matplotlib
- dlib's 68-point facial landmark predictor

## How to Run
```bash
git clone https://github.com/mel480/face-symmetry-scorer
cd face-symmetry-scorer
python3 -m venv venv
source venv/bin/activate
pip install opencv-python dlib numpy matplotlib cmake
jupyter notebook
```

## Usage
```python
analyze_face_symmetry('your_photo.jpg')
```
