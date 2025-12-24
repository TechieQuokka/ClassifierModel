# Cat vs Dog Classifier

A machine learning model for classifying images of cats and dogs.

## Files

- `cat_dog_classifier.ipynb` - Jupyter notebook containing the model training and evaluation code
- `cat_dog_classifier.pkl` - Trained classifier model
- `cat_vs_dog/` - Dataset directory

## Usage

Load and use the trained model:

```python
import pickle

# Load the model
with open('cat_dog_classifier.pkl', 'rb') as f:
    model = pickle.load(f)

# Use the model for predictions
# prediction = model.predict(your_data)
```

## Requirements

- Python 3.x
- Jupyter Notebook
- scikit-learn (or relevant ML library)
- Additional dependencies as specified in the notebook
