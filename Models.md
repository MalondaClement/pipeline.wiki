# Models Module

## 📦 Models
#### DenseASPP
```python
models.DenseASPP.DenseASPP(self, model_cfg, num_classes=19, output_stride=8)
```
[[source](https://github.com/MalondaClement/pipeline/blob/master/models/DenseASPP.py)]

##### Parameters
* __model_cfg__ - text
* __num_classes__ - text
* __output_stride__ - text

##### Returns
* DenseASPP

##### Return type
* `torch.nn.Module`

#### MobileNetDenseASPP
```python
models.MobileNetDenseASPP.DenseASPP(self, model_cfg, num_classes=19, output_stride=8)
```
[[source](https://github.com/MalondaClement/pipeline/blob/master/models/MobileNetDenseASPP.py)]

##### Parameters
* __model_cfg__ - text
* __num_classes__ - text
* __output_stride__ - text

##### Returns
* MobileNetDenseASPP

##### Return type
* `torch.nn.Module`

#### UNet
```python
models.UNet.UNet(self, num_classes, batchnorm=False)
```
[[source](https://github.com/MalondaClement/pipeline/blob/master/models/UNet.py)]

##### Parameters
* __num_classes__ - text
* __batchnorm__ - text

##### Returns
* UNet

##### Return type
* `torch.nn.Module`

## 🧰 Utils
[[source](https://github.com/MalondaClement/pipeline/blob/master/models/utils.py)]

```python
models.utils.get_model(args)
```
##### Parameters
* __args__ - text

##### Returns
* model, args

##### Return type
* `torch.nn.Module`, `helpers.ARGS.ARGS`

```python
models.utils.get_optimizer(args)
```
__DESABLE__
