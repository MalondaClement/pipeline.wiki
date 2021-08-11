# Helpers Module

### ARGS

```python
class helpers.ARGS.ARGS(self, model, dataset_path, num_classes, labels_type, batch_size=8, epochs=80)
```

[[source](https://github.com/MalondaClement/pipeline/blob/master/helpers/ARGS.py)]

##### Parameters
* __model__ (`str`) - Model name in available models list. [[list](https://github.com/MalondaClement/pipeline/wiki/Models#list-of-all-models-available)]
* __dataset_path__ (`str`) -  Path to the dataset root directory.
* __num_classes__ (`int`) - Number of classes in the dataset.
* __labels_type__ (`str`) - Label format in the dataset (`csv`, `json` or `label` (images)).
* __batch_size__ (`int`) - Batch size for dataloaders (`batch_size` != 1).
* __epochs__ (`int`) - Number of epochs for training.

##### Returns
* args

##### Return type
* `helpers.ARGS.ARGS`
