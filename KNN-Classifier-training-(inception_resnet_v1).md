## 1. Follow steps 1-3 from the following [Wiki](https://github.com/davidsandberg/facenet/wiki/Classifier-training-of-inception-resnet-v1)
## 2. Prepare Training data set
Organize images in folders, one for each class. The struture is decribed in more detail in [Step 4](https://github.com/davidsandberg/facenet/wiki/Classifier-training-of-inception-resnet-v1#4-prepare-training-datasets).

Run:  
```bash
python src/align/align_dataset_mtcnn.py ~/datasets/casia/CASIA-maxpy-clean/ ~/datasets/casia/casia_maxpy_mtcnnpy_182 --image_size 160 --margin 0
```

## 3. Classify images

`--data_dir` specifies the folder that contains the images for classification.  
`--samples_dir` contains the training images and the folder in it define the classes

```bash
python src/predictor.py --model_dir models/20170216-091149 --data_dir datasets/casia_test --samples_dir datasets/casia_mtcnnpy_182
```

### Classify with frozen model

```bash
python src/predictor.py --model_dir models/20170216-091149 --data_dir datasets/casia_test --samples_dir datasets/casia_mtcnnpy_182 --frozen_model_path /path/to/frozen.pb
```