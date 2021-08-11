# Learning Module

## Learner 🤖

```python
train_epoch(dataloader, model, criterion, optimizer, lr_scheduler, epoch, validClasses, void=-1, args=None)
```
##### Parameters
* __dataloader__ (`torch.utils.data.DataLoader`) - Dataloader with training data (`dataloaders["train"]`).
* __model__ (`torch.nn.Module`) - Model return by `get_model` function.
* __criterion__ - Loss function.
* __optimizer__ - Optimizer used by function to update models parameters.
* __lr_scheduler__ -
* __epoch__ (`int`) - Current epoch number.
* __validClasses__ (`list`) - List of all valid classes in the dataset.
* __void__ - Void class.
* __args__ (`helpers.ARGS.ARGS`) - Object with all arguments used during training.

##### Returns
* (average loss, average accuracy)

##### Return type
* `tuple`

```python
validate_epoch(dataloader, model, criterion, epoch, classLabels, validClasses, void=-1, maskColors=None, folder='baseline_run', args=None)
```
##### Parameters
* __dataloader__ (`torch.utils.data.DataLoader`) - Dataloader with training data (`dataloaders["test"]` or `dataloaders["val"]`).
* __model__ (`torch.nn.Module`) - Model return by `get_model` function.
* __criterion__ - Loss function.
* __epoch__ (`int`) - Current epoch number.
* __classLabels__ (`list`) - List of all classes names.
* __validClasses__ (`list`) - List of all valid classes in the dataset.
* __void__ - Void class.
* __maskColors__ (`numpy.array`) - Array of colors mask for each class.
* __folder__ (`str`) - Save path (unused).
* __args__ (`helpers.ARGS.ARGS`) - Object with all arguments used during training.

##### Returns
* (average loss, average accuracy, miou)

##### Return type
* `tuple`

## Utils 🧰

```python
get_dataloader(dataset, args)
```
##### Parameters
* __dataset__ (`class`)- Dataset class (not an instance).
* __args__ (`helpers.ARGS.ARGS`) - Object with all arguments used during training.

##### Returns
* Dictionary with dataloaders for train, test and val set.

##### Return type
* `dict`

##### Example

```python
from helpers.ARGS import ARGS
from datasets.tunnel import Tunnel
from learning.utils import get_dataloader

Dataset = Tunnel

args = ARGS("DeepLabV3_Resnet50", "batch_17", len(Dataset.validClasses), labels_type="csv", batch_size=4, epochs=300)

dataloaders = get_dataloader(Dataset, args)
```
