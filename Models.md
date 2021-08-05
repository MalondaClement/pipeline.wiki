# Models Module

## 📦 Models
### DenseASPP
```python
class models.DenseASPP.DenseASPP(self, model_cfg, num_classes=19, output_stride=8)
```
[[source](https://github.com/MalondaClement/pipeline/blob/master/models/DenseASPP.py)]

##### Parameters
* __model_cfg__ - configure model (configurations are in `models.configs`). Four configurations are available for this model: _DenseASPP121_, _DenseASPP161_, _DenseASPP169_ and _DenseASPP201_.
* __num_classes__ - number of classes in the dataset
* __output_stride__ - configure output size (can only be `8` or `16`)

##### Returns
* DenseASPP

##### Return type
* `torch.nn.Module`

### MobileNetDenseASPP
```python
class models.MobileNetDenseASPP.DenseASPP(self, model_cfg, num_classes=19, output_stride=8)
```
[[source](https://github.com/MalondaClement/pipeline/blob/master/models/MobileNetDenseASPP.py)]

##### Parameters
* __model_cfg__ - configure model (configurations are in `models.configs`). Only one config is available for this model: _MobileNetDenseASPP_.
* __num_classes__ - number of classes in the dataset
* __output_stride__ - configure output size (can only be `8` or `16`)

##### Returns
* MobileNetDenseASPP

##### Return type
* `torch.nn.Module`

### UNet
```python
class models.UNet.UNet(self, num_classes, batchnorm=False)
```
[[source](https://github.com/MalondaClement/pipeline/blob/master/models/UNet.py)]

##### Parameters
* __num_classes__ - number of classes in the dataset
* __batchnorm__ -

##### Returns
* UNet

##### Return type
* `torch.nn.Module`

## 🧰 Utils
[[source](https://github.com/MalondaClement/pipeline/blob/master/models/utils.py)]
### Get Model
```python
models.utils.get_model(args)
```

This function takes `args` object and uses `args.model` value to return model. Updates `args.is_pytorch_model` value and return `model ` and `args`.

##### Parameters
* __args__ - object with all arguments used during training.

##### Returns
* model, args

##### Return type
* `torch.nn.Module`, `helpers.ARGS.ARGS`

### Get Optimizer (:warning: __NOT IMPLEMENTED__)

```python
models.utils.get_optimizer(args)
```

##### Parameters
* __args__ - text
