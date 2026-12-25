# Waste classification from colour and texture

Can a small set of visual features separate two kinds of waste? Upload a photo in Streamlit to compare it with the average image in each class, **biodegradable** and **non-biodegradable**.

## Run the demo

```sh
python -m pip install -r requirements.txt
python -m streamlit run app/app.py
```

The [included model](models/waste_model.json) records **40 training images per class**. You can try it without downloading a dataset. To see the effect of lighting, compare two photos of the same object against different backgrounds.

## From pixels to a prediction

1. [Pillow](src/features.py) converts the photo to RGB and resizes it to 160 × 160 pixels.
2. The extractor calculates 12 features, including channel means, colour ratios, brightness and roughness.
3. [The predictor](src/predict.py) compares those values with both class averages and chooses the closer one. If the JSON file is missing, it uses built-in reference values.

The displayed confidence measures the gap between two distances. It is not a calibrated probability. The model classifies the whole frame, so a bright background can influence the result as much as the object itself.

## Train on your own images

Put labelled photos in both folders below. Keep a separate set of unseen images to evaluate the result.

```text
dataset/train/biodegradable/
dataset/train/non_biodegradable/
```

Run `python src/train_model.py` to replace the JSON model with the two new averages. The [training script](src/train_model.py) reads only the training folders. It does not automatically score a validation set.

[Dataset notes](dataset/README.md) · [Streamlit interface](app/app.py) · [MIT license](LICENSE)
