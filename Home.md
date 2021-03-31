# This is the 'SML AI' Wiki
This wiki summarizes and shows which functions are available.
* [General](#general)
* [Matrix library](#matrix)
  * [Addition and subtracion](#adding-and-subtracting-matrices)
  * [Multiplication](#multiplying-matrices)
  * [Dividing](#dividing-matrices)
* [AI library](#ai-library)
  * [Create a model](#create-a-model)
  * [Prediction](#predict)
  * [Backpropagation](#single-backpropagation-step)
  * [Hyperparameter](#hyperparameter)

This Reposite is using the foldl and iter function which can be found on [wikipedia](https://de.wikipedia.org/wiki/Standard_ML#Die_Faltungsprozedur_foldl_f%C3%BCr_Listen)
# General
### Important!
This library currently uses only accepts **matrices with real numbers**, using int raises some errors. 

To convert a matrix of ints to a matrix of reals, use the function ```to_real <int matrix>```, which converts your int matrix into a matrix of reals.

#
# Matrix library wiki
### Adding and subtracting matrices
You can add and subtract matrices with 
```SML
add X Y
add [[1.0, 2.0]] [[3.0, 4.0]]; (* >> [[4.0, 6.0]] *) 

sub X Y
sub [[1.0, 2.0]] [[3.0, 4.0]]; (* >> [[~2.0, ~2.0]] *)
```
### Multiplying matrices
* With matrices
``` SML
dot X Y
dot [[2.0,3.0,4.0],[3.0,1.0,6.0]] [[1.0,2.0],[3.0,4.0],[5.0,6.0]]; (* >> [[31.0,40.0],[36.0,46.0]] *)
```
* With matrices values
```SML
mult X Y
mult [[1.0,2.0,3.0],[4.0,5.0,6.0]] [[6.0,5.0,4.0],[3.0,2.0,1.0]] (* >> [[6.0,10.0,12.0],[12.0,10.0,6.0]] *)
```
* With a constant
```SML
mul X n
mul [[1.0, 2.0, 3.0], [4.0,5.0,6.0]] 2.0 (* >> [[2.0,4.0,6.0],[8.0,10.0,12.0]] *)
```
### Dividing matrices
* Divided with a constant
``` SML
div_m X n
div_m [[2.0,3.0,4.0]] 2.0; (* >> [[1.0,1.5,2.0]] *)
```
* Divided with another matrix
``` SML
div_m_n_m X Y
div_m_n_m [[2.0,3.0,4.0],[3.0,2.0,1.0]] [[2.0,3.0,4.0],[3.0,2.0,1.0]]; (* >> [[1.0,1.0,1.0],[1.0,1.0,1.0]] *) 
```
### Outer
``` SML
outer X Y
outer [1.0,2.0,3.0] [3.0,2.0,1.0]; (* >> [[3.0,2.0,1.0],[6.0,4.0,2.0],[9.0,6.0,3.0]] *)
```
# AI library
## Create a model
You can create a model with any shape that you want with the function ```create_model```. Example:
``` SML
create_model [shape]
create_model [3,4,5,2] (* >> {weights:..., biases:...} *)
```
The model consist of a record with a list of weights and a list of biases. For accessing to the weights/biases simply write ```#weights <model>```.
## predict
``` SML
predict X model
predict train_set_input model (* >> f(x) *)
```
## Backpropagation
### Single backpropagation step
``` SML
backpropagation X Y model
backpropagation X Y model (* >> ( (new_weight_hidden, new_weight_out), (new_bias_hidden, new_bias_out) ) *)
```
### Backpropagation with iterations
``` SML
interations := <new value>;
backprop X Y model
backprop X Y model (* >> ( (new_weight_hidden, new_weight_out), (new_bias_hidden, new_bias_out) ) *)
```
## Hyperparameter
This is a list of all the hyperparameter with their default values.
To edit any of these hyperparameter, just write:
``` SML
interations := <new value>;
```
To access the value of a hyperparameter, just write:
``` SML
val content = !interations
```
| Hyperparameter | default value | Description |
| -------------- | ------------- | ----------- |
| interations    | 10            | The number of interations for each epoch |
| lr             | 0.01          | The learning rate of the model |
| error_history | [~1.0] | The error for eache interation saved in a list for analysis purpuses |
| decimal_places | 4             | The number of decimal places for a generated random number |
| seed           | 2534          | The seed of the random number generator |
| generator_b    | 424           | A value for the random number generator |
| Xval           | 1             | The incrementation of generated random numbers |
