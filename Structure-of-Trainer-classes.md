## Trainer: Interface for general Trainer classes
- attributes
	- dataset
	- model
	- data_module
	- train_dataset
	- test_dataset
- getter
	- dataset
	- train_dataset
	- test_dataset
- setter
	- dataset
	- model
	- dataset
	- train_dataset
	- test_dataset
- logic
	- fetch data (from file system or remote server)
	- preprocess features
	- encode labels
	- split data into train and test
	- method to convert 2 list to dataset/dict -> converts X_train + y_train to train_dataset
	- train
	- save model (into file system or remote server)
## TransformerTrainer: Interface for Transformer models
- inherits from Trainer
- getter
	- trainer
	- trainingsargs
	- model_config
	- processor
- setter
	- model_config
- logic
	- tokenize feature
# References
## Links
- 
## Sources
- https://d2l.ai/chapter_linear-regression/oo-design.html#training
- https://github.com/d2l-ai/d2l-en/blob/master/d2l/torch.py
- https://clean-code-developer.de/weitere-infos/solid/
- https://huggingface.co/docs/transformers/model_doc/trocr#trocr
