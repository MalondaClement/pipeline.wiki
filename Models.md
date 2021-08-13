# Models Module

## Models📦

##### __List of all models available__
* __Pytorch__ :
    * DeepLabV3_Resnet50;
    * DeepLabV3_Resnet101;
    * DeepLabV3_MobileNetV3;
    * FCN_Resnet50;
    * FCN_Resnet101.
* __External__ :
    * DenseASPP121;
    * DenseASPP161;
    * DenseASPP169;
    * DenseASPP201;
    * MobileNetDenseASPP;
    * UNet;

### DenseASPP
```python
class models.DenseASPP.DenseASPP(self, model_cfg, num_classes=19, output_stride=8)
```
[[source](https://github.com/MalondaClement/pipeline/blob/master/models/DenseASPP.py)]

##### Parameters
* __model_cfg__ - Configure model (configurations are in `models.configs`). Four configurations are available for this model: _DenseASPP121_, _DenseASPP161_, _DenseASPP169_ and _DenseASPP201_.
* __num_classes__ - Number of classes in the dataset
* __output_stride__ - Configure output size (can only be `8` or `16`)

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
* __model_cfg__ - Configure model (configurations are in `models.configs`). Only one config is available for this model: _MobileNetDenseASPP_.
* __num_classes__ - Number of classes in the dataset
* __output_stride__ - Configure output size (can only be `8` or `16`)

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
* __num_classes__ - Number of classes in the dataset
* __batchnorm__ -

##### Returns
* UNet

##### Return type
* `torch.nn.Module`

## Utils 🧰
[[source](https://github.com/MalondaClement/pipeline/blob/master/models/utils.py)]
### Get Model
```python
models.utils.get_model(args)
```

This function takes `args` object and uses `args.model` value to return model. Updates `args.is_pytorch_model` value and return `model ` and `args`.

##### Parameters
* __args__ - Object with all arguments used during training.

##### Returns
* (model, args)

##### Return type
* `torch.nn.Module`, `helpers.ARGS.ARGS`

##### Example
```python
from helpers.ARGS import ARGS
from datasets.tunnel import Tunnel

Dataset = Tunnel

args = ARGS("DenseASPP121", "dataset_path", len(Dataset.validClasses), labels_type="csv", batch_size=8, epochs=300)

model, args = get_model(args)
```
### Get Optimizer (:warning: __NOT IMPLEMENTED__)

```python
models.utils.get_optimizer(args)
```

##### Parameters
* __args__ - Object with all arguments used during training.
