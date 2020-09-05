# Overview
Based on the input given it in `config.yml`, the pipeline can be used to either
1. Train a classifier to recognize plant species
2. Apply a pre-trained classification model
3. Test a pre-trained classification model
4. Do both #2 and #3 at the same time
5. Do #2 using the model from #1
6. Do #3 using the model from #1
7. Do both #5 and #6 at the same time

This is all done through two different configuration parameters in `config.yml`:
## `truth`
This is a dictionary of key-values pairs, where the keys are each dataset ID from the `samples.tsv` file and the values are themselves dictionaries containing two key-value pairs:
1. `path` (required) - the path to a tab-delimited file containing two columns: 1) the ID of each segment and 2) the species label
2. `train_all` (optional) - a boolean denoting whether to use all of the data for training or half for training and the other half for testing

## `model`
This is the path to a pre-trained model, which will be used by the pipeline to predict the species of every segment in the datasets you've provided.

# Instructions
## 1. Train a classifier to recognize plant species
1. Run the pipeline up to (but not including!) the classification step
2. Manually label the segments created by the pipeline
3. Provide the manually created labels as a truth set
4. Comment out the `model` config option
## 2. Apply a pre-trained classification model
1. Specify the path to the model in the `model` config option
2. Comment out the `truth` config option
## 3. Test a pre-trained classification model
1. Follow steps 1-3 for #1
2. Provide the pre-trained model in the `model` config option
## 4. Do both #2 and #3 at the same time
## 5. Do #2 using the model from #1
## 6. Do #3 using the model from #1
## 7. Do both #5 and #6 at the same time