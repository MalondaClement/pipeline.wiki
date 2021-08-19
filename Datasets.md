# Datasets Module

## Datasets
### Cityscapes 🌆
```python
class datasets.cityscapes.Cityscapes(self, root, split='train', labels_type="label", transform=None, target_transform=None, transforms=None)
```
[[source](https://github.com/MalondaClement/pipeline/blob/master/datasets/cityscapes.py)]

##### Parameters
* __root__ (`str`) - Root directory of dataset where directory `leftImg8bit` and `gtFine` or `gtCoarse` are located.
* __split__ (`str`) - The image split to use, train, test or val if `mode="fine"` otherwise train, train_extra or val.
* __labels_type__ (`str`) - (unused)
* __transform__ - A function/transform that takes in a PIL image and returns a transformed version. E.g, transforms.RandomCrop
* __target_transform__ - A function/transform that takes in the target and transforms it.
* __transforms__ - A function/transform that takes input sample and its target as entry and returns a transformed version.

##### Returns
* Cityscapes

##### Return type
* `datasets.cityscapes.Cityscapes`

#### Methods
```python
__getitem__(self, index)
```

### MiniCity 🌆
```python
class datasets.minicity.MiniCity(self, root, split='train', labels_type="label", transform=None, target_transform=None, transforms=None)
```
[[source](https://github.com/MalondaClement/pipeline/blob/master/datasets/minicity.py)]

##### Parameters
* __root__ (`str`) - Root directory of dataset where directory `leftImg8bit` and `gtFine` are located.
* __split__ (`str`) - The image split to use, train, test or val if mode=”fine” otherwise train, train_extra or val.
* __labels_type__ (`str`) - (unused)
* __transform__ - A function/transform that takes in a PIL image and returns a transformed version. E.g, transforms.RandomCrop
* __target_transform__ - A function/transform that takes in the target and transforms it.
* __transforms__ - A function/transform that takes input sample and its target as entry and returns a transformed version.

##### Returns
* MiniCity

##### Return type
* `datasets.minicity.MiniCity`

#### Methods
```python
__getitem__(self, index)
```

### Tunnel 🚘
```python
class datasets.tunnel.Tunnel(self, root, split='train', labels_type="csv", transform=None, target_transform=None, transforms=None)
```
[[source](https://github.com/MalondaClement/pipeline/blob/master/datasets/tunnel.py)]

##### Parameters
* __root__ (`str`) - Root directory of dataset where directory `images` and `jsons` or `csvs` are located.
* __split__ (`str`) - The image split to use, train, test or val (`images/train`, `images/test` and `images/val`).
* __labels_type__ (`str`) - Format used labels csv, json or label.
* __transform__ - A function/transform that takes in a PIL image and returns a transformed version. E.g, transforms.RandomCrop
* __target_transform__ - A function/transform that takes in the target and transforms it.
* __transforms__ - A function/transform that takes input sample and its target as entry and returns a transformed version.

##### Returns
* Tunnel

##### Return type
* `datasets.tunnel.Tunnel`

#### Methods
```python
__getitem__(self, index)
```
##### Parameters
* __index__ - Index

##### Returns
* (image, target, filepath)

##### Return type
* `tuple`

```python
__len__(self)
```

##### Returns
* Number of element in the split

##### Return type
* `int`

```python
__read_json(self)
```
Private method used to read json file label when `labels_type` is `json`.

```python
__read_csv(self)
```
Private method used to read json file label when `labels_type` is `csv`.

#### Tunnel directories architecture

```
-── dataset
    ├── images (all images are inside)
    │   ├ train
    │   └ test
    ├── labels (create in the fonction if it not exists)
    ├── jsons (dir with all json file )
    └── csvs (dir with all csv file )
```
