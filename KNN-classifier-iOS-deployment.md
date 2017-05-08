## 1. Freeze model

```
python src/freeze_graph.py /path/to/model/ /path/to/frozen.pb
```

## 2. Optimize frozen model

```
python src/optimize_for_inference.py --input=/path/to/frozen.pb --output=/path/to/final.pb --output_names=embeddings,knn_predictions --frozen_graph=True --input_names=input,phase_train,knn_embeddings,knn_train_embeddings,knn_num_labels,knn_train_labels --placeholder_type_enum="1,10,1,1,3,3"
```