## 1. Freeze model

```
bazel-bin/tensorflow/python/tools/freeze_graph --input_graph=/path/to/knn_classifier_model_graph.pb --input_checkpoint=/path/to/knn_classifier_model.ckpt --output_node_names=embeddings,knn_predictions --output_graph=/path/to/frozen.pb
```

## 2. Optimize frozen model

```
bazel-bin/tensorflow/python/tools/optimize_for_inference --input=/path/to/frozen.pb --output=/path/to/final.pb --output_names=embeddings,knn_predictions --frozen_graph=True --input_names=input,phase_train,knn_embeddings,knn_train_embeddings,knn_num_labels,knn_train_labels
```