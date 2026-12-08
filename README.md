# EcoSort — Intelligent Waste Classification and Material Recovery

**PRML project | Gorentla Koushik | IIT Dharwad**

EcoSort is an image-based waste-classification prototype. It predicts one of six TrashNet waste categories from an image and provides a basic material-recovery suggestion for the predicted category.

> This is an academic prototype. It does not operate a physical sorting system, and its predictions should not be treated as a substitute for local waste-handling guidance.

## Project highlights

- Six image categories: cardboard, glass, metal, paper, plastic, and trash.
- Transfer learning with an ImageNet-pretrained MobileNetV2 feature extractor.
- Image resizing to 224 × 224 and an 80:20 training/validation split.
- Data augmentation with random horizontal flips, rotations, and zoom.
- Evaluation using validation accuracy/loss, a confusion matrix, and class-wise precision, recall, and F1-score.
- Rule-based material-recovery suggestions based on the predicted class.

## Dataset

The notebook downloads the TrashNet dataset identified as `feyzazkefe/trashnet` using KaggleHub. It expects folders for the six categories listed above.

The executed project run used 2,527 images: 2,022 for training and 505 for validation. The dataset itself is not included in this repository; it is retrieved by the notebook when run.

## Model and training

The notebook uses MobileNetV2 with ImageNet weights and removes its original classification head. The backbone is frozen for the reported run. A classification head consisting of global average pooling, dropout (0.3), and a six-unit softmax output is trained.

Reported configuration:
- Input size: 224 × 224 × 3
- Batch size: 32
- Epochs: 10
- Optimizer: Adam, learning rate 0.001
- Loss: categorical cross-entropy

## Results

The executed notebook reports the following results on its 505-image validation subset:

| Metric | Result |
|---|---:|
| Validation accuracy | 83.56% |
| Validation loss | 0.4762 |
| Weighted precision | 0.83 |
| Weighted recall | 0.84 |
| Weighted F1-score | 0.83 |

The validation set is a split of the downloaded dataset, not an independent external test set. The sample prediction shown in the project materials is illustrative and is not independent test performance. The trash category had the lowest reported recall (0.44), so results should be interpreted with that limitation in mind.

## Material-recovery mapping

The notebook maps each predicted category to a simple suggestion:
- Cardboard → flatten clean cardboard and send it for recycling.
- Glass → separate safely for suitable recycling.
- Metal → collect for material recovery and recycling.
- Paper → collect clean paper for reuse or recycling.
- Plastic → separate and send to an appropriate recycling stream.
- Trash → follow appropriate local waste-management practices.

These are general suggestions; local acceptance rules and material condition can vary.

## Repository contents

- `notebooks/ecosort.ipynb` — project notebook with dataset download, preprocessing, training, evaluation, inference, and recovery mapping.
- `research/research_paper.pdf` — project research paper.
- `presentation/project_presentation.pdf` — project presentation.
- `requirements.txt` — Python package dependencies.

## Run the notebook

1. Clone or download this repository.
2. Install the dependencies listed in `requirements.txt` in a Python environment compatible with TensorFlow.
3. Start Jupyter Notebook or JupyterLab and open `notebooks/ecosort.ipynb`.
4. Run the notebook cells in order. The notebook downloads the dataset through KaggleHub.

The first run may take time because the dataset and pretrained model weights must be downloaded. Depending on Kaggle's current access requirements, KaggleHub may require Kaggle credentials or dataset access.

## Limitations and future work

The reported evaluation uses one 80:20 validation split and does not include an independent external test set or real-world deployment evaluation. Future work could include testing on more diverse images, improving performance on the trash class, fine-tuning, confidence thresholds, and a practical sorting interface.

## Author

**Gorentla Koushik**  
B.Tech, Electrical Engineering — IIT Dharwad  
Email: ee23bt014@iitdh.ac.in
