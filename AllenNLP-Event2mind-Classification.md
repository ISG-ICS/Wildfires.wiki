[![Open Source Love](https://badges.frapsoft.com/os/v1/open-source-150x25.png?v=103)](https://github.com/ellerbrock/open-source-badges/)

# 🚘 How to use Event2mind to do reaction/intent classification on tweets text through AllenNLP?

## Contents
- AllenNLP Introduction
- Event2mind Downloading
- Event2mind Prediction

## AllenNLP Introduction
Official Website: [AllenNLP](https://allennlp.org/)

Try to play with the demo website to know the usage of Event2mind: [Event2mind Demo](https://demo.allennlp.org/event2mind)

An open-source NLP research library, built on PyTorch. AllenNLP makes it easy to design and evaluate new deep learning models for nearly any NLP problem, along with the infrastructure to easily run them in the cloud or on your laptop. AllenNLP includes reference implementations of high quality models for both core NLP problems (e.g. semantic role labeling) and NLP applications (e.g. textual entailment). 

## Event2mind Downloading
Use the code below to download the pre-trained Event2mind model from website.
```python
wget.download("https://s3-us-west-2.amazonaws.com/allennlp/models/event2mind-2018.10.26.tar.gz", {model_path})
```

## Event2mind Prediction
The Event2Mind dataset proposes a commonsense inference task between events and mental states. In particular, it takes events as lightly preprocessed text and produces likely intents and reactions for participants of the event. This model is a reimplementation of [the original Event2Mind neural inference model (Rashkin et al, 2018)](https://www.semanticscholar.org/paper/Event2Mind%3A-Commonsense-Inference-on-Events%2C-and-Rashkin-Sap/b7fbce48dfd734adbab95c669c290d9e4aaf3272) and was trained on [the Event2Mind corpus](https://github.com/uwnlp/event2mind/tree/9855e83c53083b62395cc7e1af6ee9411515a14e/docs/data). It achieved unigram recall of 36% for Person X’s intent, 41% for Person X’s reaction and 65% for others’ reactions.

**Prediction as a Library:**
```python
from allennlp.predictors.predictor import Predictor
predictor = Predictor.from_path({model_path})
predictor.predict(
  source="PersonX drops a hint"
)
```




## Author
Yutong Wang / [@RainyTong](https://github.com/RainyTong)

