# iris-classification

Compare classifiers on the Iris flower dataset with cross-validation.

## How it works

Three classifiers are scored with 5-fold cross-validation on standardised features.

## Run

```bash
pip install -r requirements.txt
python main.py
python -m unittest
```

## Example output

```
logistic regression    accuracy 0.960 +/- 0.039
k-nearest neighbours   accuracy 0.960 +/- 0.025
decision tree          accuracy 0.960 +/- 0.025
```

## Limitations

Iris has only 150 flowers, so differences between models are not meaningful.
