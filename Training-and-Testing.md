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
This is a dictionary of key-values pairs, where the keys are each 

## `model`
This is the path to a pre-trained model, which should be used on every dataset you've provided.