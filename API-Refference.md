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
