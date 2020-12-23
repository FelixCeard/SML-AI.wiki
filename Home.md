# This is the 'SML AI' Wiki
This wiki summarizes and shows which functions are available.
* [Matrix library](#matrix)
  * [Addition and subtracion](https://github.com/FelixCeard/SML-AI/wiki/Home/_edit#adding-and-subtracting-matrices)
  * [Multiplication](https://github.com/FelixCeard/SML-AI/wiki/Home/_edit#multiplying-matrices)
  * [Dividing](https://github.com/FelixCeard/SML-AI/wiki/Home/_edit#dividing-matrices)
* [AI library](#ai)
  * [Prediction](https://github.com/FelixCeard/SML-AI/wiki/Home/_edit#predict)
  * [Backpropagation](https://github.com/FelixCeard/SML-AI/wiki/Home/_edit#single-backpropagation-step)
  * [Hyperparameter](https://github.com/FelixCeard/SML-AI/wiki/Home/_edit#hyperparameter)

This Reposite is using the foldl and iter function which can be found on [wikipedia](https://de.wikipedia.org/wiki/Standard_ML#Die_Faltungsprozedur_foldl_f%C3%BCr_Listen)
***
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
### predict
``` SML
predict X W1 W2 B1 B2
predict train_set_input Weight_hidden Weight_out Bias_hidden Bias_out (* >> f(x) *)
```
# Backpropagation
### Single backpropagation step
``` SML
backpropagation X Y W1 W2 B1 B2
backpropagation X Y W1 W2 B1 B2 (* >> ( (new_weight_hidden, new_weight_out), (new_bias_hidden, new_bias_out) ) *)
```
### Backpropagation with iterations
``` SML
backprop X Y W_hidden W_out B_hid B_out
backprop X Y W_hidden W_out B_hid B_out (* >> ( (new_weight_hidden, new_weight_out), (new_bias_hidden, new_bias_out) ) *)
```
# Hyperparameter
This is a list of all the hyperparameter with their default values.
To edit any of these hyperparameter, just write:
``` SML
interations := <new value>;
```
| Hyperparameter | default value | Description |
| -------------- | ------------- | ----------- |
| interations    | 10            | The number of interations for each epoch |
| lr             | 0.01          | The learning rate of the model |
| decimal_places | 4             | The number of decimal places for a generated random number |
| seed           | 2534          | The seed of the random number generator |
| generator_b    | 424           | A value for the random number generator |
| Xval           | 1             | The incrementation of generated random numbers |
