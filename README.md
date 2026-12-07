# Assignment 12 · Neural networks for everyday object classification

**Kacem Djilali Beloufa | Willis College · BIA 230**

[Open the notebook in Google Colab](https://colab.research.google.com/github/kacem1995/Assignment-12/blob/main/Assignment_12.ipynb) · [Read the two-page report](Assignment_12_Report.pdf)

## Run in Colab

1. Open the notebook using the link above once it is on the repository's main branch. Alternatively, visit Google Colab, choose File → Upload notebook, and select Assignment_12.ipynb.
2. Select Runtime → Run all. At the upload prompt, select the original Willis College archive, images.zip or images (1).zip. Keep it zipped. It should contain 309 JPEG files under images/category/.
3. Check that the setup cell prints **Training engine: TensorFlow/Keras**. A standard Colab CPU runtime is sufficient. All five networks train for 20 epochs. The decision rule selects the configuration with the highest final validation accuracy, then the lowest validation loss.
4. Download Assignment_12_Report.pdf from Colab’s Files panel. The last cell builds it from the active run and embeds the repository link. Save the executed notebook and upload it with the regenerated PDF to GitHub; submit the PDF in the course drop box.

## Experiments

The five object classes are dalmatian, dollar bill, pizza, soccer ball, and sunflower. The notebook reads JPEGs into normalized 24 × 24 RGB arrays, reserves a stratified test set, and uses a separate validation set. It compares a 64-unit Adam baseline with a wider layer, a second hidden layer, SGD, and horizontal flipping. A logistic regression comparator uses the same flattened inputs and data split.

The outputs include class samples, training and validation curves, validation scores for all five configurations, test accuracy and macro scores, a per-class classification report, and a confusion matrix. The PDF discusses image tagging, deployment, limitations, and future work.

## Execution environments

The included PDF and saved notebook outputs were generated locally using the scikit-learn MLP fallback. The selected network scored 39/62 (62.9%) on the held-out images. Logistic regression scored 47/62 (75.8%). TensorFlow/Keras uses its own initializers and optimizer implementation, so model selection and results can differ. The notebook automatically uses Keras whenever TensorFlow is installed.

For a local Keras run, install tensorflow, scikit-learn, numpy, matplotlib, pillow and jupyter. Place the ZIP beside the notebook, or set COURSE_IMAGES to its full path. Use Run All. For dataset background, see [Caltech 101](https://doi.org/10.22002/D1.20086).
