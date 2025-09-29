# model

Model classes used in DiCleave.

<br>

## `CLASS model.AutoEncoder`

Autoencoder is implemented as a Python class.

When initialize an instance, AutoEncoder accepts a string as its name.


### `forward(input)`

This is the essential function of AutoEncoder, which defines how input is processed by model. `forward()` takes a 1*800 tensor as input.

**Returns**

`forward()` returns a three-tuple `(encoder_out, decoder_out, input)`.

* encoder_out: a tensor that generated from the encoder
* decoder_out: the restored tensor that generated from the decoder
* input: tensor of input itself

<br>

## `CLASS model.CNNModel(task, name="model")`

The model structure of DiCleave. task accepts "binary" or "multi".  The structure of model has slightly difference based on task.

### `forward(input, embed)`

Define the data flow within model.

* input: a 13*14 tensor which represents the cleavage window
* embed: pre-miRNA secondary structure as a 1*64 tensor

**Returns**

The returns of `forward()` depends on `task`. For binary task, it returns a float, while for multiple classification task, it returns a three-tuple which indicates the possibility of each class.

<br>
<br>

# dc

Useful functions when utilizing DiCleave are collected here.

<br>

## `CLASS dc.ModelQ(k)`

A class used to store models during training. `k` designates how many models can be stored in training process (top-k model).

### `size()`

Return the number of models stored in queue (the size of queue).

### `stack()`

If the number of models in queue is less than k, than add the current model to queue; Else pop the earliest model out and add the current model to queue.

<br>

## `dc.one_hot_encoding(dataframe, column, token)`

Encode strings with given token.

* dataframe: this function takes a pandas dataframe as input
* column: a string to designate which column to be encoded
* token: token used to encode a given string

**Returns**

Return a tensor with same length as the input, and the demension of token size.

<br>

## `dc.confusion_mtx(y_pred, y_true, task)`

Calculate confusion matrix based on the prediction and label.

* y_pred: n*1 tensor for binary classification; n*3 tensor for multiple classification. n represents the number of samples
* y_true: label tensor of samples. must have the same length as y_pred
* task: accept two values, "binary" and "multi"

**Returns**

If `task="binary"`, return a list of `[tn, fp, fn, tp]`. If `task="multi"`, return confusion matrix in tensor form, where rows indicate label values and columns indicate predicted values.

<br>

## `dc.bi_metrics(confusion_list)`

Calculate accuracy, precision, recall, specificity, sensitivity and f1-score from a confusion list `[tn, fp, fn, tp]`.

**Returns**

Return metrics in `[acc, pre, rec, spe, sen, f_one]` form.

<br>

## `dc.multi_metrics(mtx)`

Calculate accuracy, precision, recall, specificity, sensitivity and f1-score from a confusion matrix tensor. Note that these metrics are calculated as the macro-averaging way.

**Returns**

Return metrics in `[acc, pre, rec, spe, sen, f_one]` form.

<br>

## `dc.save_paras(model, path, filename)`

Save model parameters to a designated directory.

* model: nn.Module whose parameters will be saved
* path: string as designated directory to save model parameters
* filename: the name of saved model parameters

<br>

## `dc.print_bar()`

Print a bar as well as current time.

<br>

## `dc.del_files(path, chars)`

Delete files with specified chars.

* path: string as directory
* chars: specified chars that files that are wished to be deleted contain

<br>

## `dc.train_step(mdl, inputs, embeds, labels)`

One training step of a mini-batch.

* mdl: model to be trained
* inputs: input tensor used in `mdl`
* embeds: embedding tensor used in `mdl`
* labels: label tensor used in `mdl`

**Returns**

Return a tuple of `(loss, predictions)`. Loss value is calculated based on model's loss function. Prediction is a tensor as the output of model.

<br>

## `dc.valid_step(mdl, inputs, embeds, labels)`

One validation step of a mini-batch (of validation set). 

* mdl: model to be valided. the model is in evaluate mode during validation
* inputs: input tensor used in `mdl`
* embeds: embedding tensor used in `mdl`
* labels: label tensor used in `mdl`

**Returns**

Return a tuple of (loss, predictions).

<br>

## `dc.bi_train(mdl, train_loader, valid_loader, epochs, num_mdl=3, tolerance=3, verbose=False)`

**[Deprecated] Will be deleted in the future.**

Train models as binary classifiers.

* mdl: model to be trained
* train_loader: an instance of `torch.utils.data.DataLoader`. used to iterate training data
* valid_loader: an instance of `torch.utils.data.DataLoader`. used to iterate validation data
* epochs: max training epoch of training
* num_mdl: the number of models to be stored in model queue
* tolerance: when validation performance drops, how many time to tolerate it and continue training. this parameter is corresponding to early-stopping
* verbose: if `True`, the detail of each step will print out

**Returns**

Return a tuple of `(ModelQ, mdl)`. `ModelQ` stored top-k models (designated by `num_mdl`) and `mdl` is the model when training stops (either by early-stopping or reaching max epoch).

<br>

## `dc.multi_train(mdl, train_loader, valid_loader, epochs, num_mdl=3, tolerance=3, verbose=False)`

**[Deprecated] Will be deleted in the future.**

Train models as multiple classifiers.

* mdl: model to be trained
* train_loader: an instance of `torch.utils.data.DataLoader`. used to iterate training data
* valid_loader: an instance of `torch.utils.data.DataLoader`. used to iterate validation data
* epochs: max training epoch of training
* num_mdl: the number of models to be stored in model queue
* tolerance: when validation performance drops, how many time to tolerate it and continue training
* verbose: if `True`, the detail of each step will print out

**Returns**

Return a tuple of `(ModelQ, mdl)`. `ModelQ` stored top-k models (designated by `num_mdl`) and `mdl` is the model when training stops (either by early-stopping or reaching max epoch).

<br>

## `dc.train(model, loader_t, loader_v, epoch, k, t)`

Train a DiCleave model.

* model: model to be trained
* loader_t: an instance of `torch.utils.data.DataLoader`. This is the data loader for training set
* loader_v: an instance of `torch.utils.data.DataLoader`. This is the data loader for validation set
* epoch: the number of maximum epoch during training
* k: top-k model will be stored after training
* t: a parameter that controls early-stopping. The value should be an integer. The higher the value, the training process has more tolerance to overfitting (in other words, more likely not to early-stopping)

**Returns**

Return an instance of `ModelQ`, which stores top-k models during training.

<br>

## `dc.evaluate(mdl, test_loader, returns=False)`

Evaluate model on test set.

* mdl: model to be evaluated. the `task `attribute of model must be given (neither "binary" or "multi")
* test_loader: an instance of `torch.utils.data.DataLoader`. used to iterate test data
* returns: wheather return the prediction of model

**Returns**

if `returns=True`, return raw predictions, labelling predictions and true labels in a three-tuple.

<br>

## `dc.predict(mode, model, dataloader)`

Use trained DiCleave model to predict whether a given  pattern contains cleavage site in its middle.

* mode: DiCleave mode, accept "3", "5" and "multi". The value "3" indicates that DiCleave assumes all cleavage patterns are from 3' arm of pre-miRNAs. By selecting value "multi", DiCleave will entry multiple classification mode
* model: An instance of DiCleave. if mode is either "3" or "5", then model should be an instance of binary model, others model should be an instance of multiple classification model
* dataloader: An instance of `torch.utils.data.DataLoader` which contains the patterns you want to predict

**Returns**

* raw_prediction_list: Raw output of DiCleave model
* prediction_list: Label predicted by DiCleave
