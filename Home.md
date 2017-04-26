# Starcraft II Replay Analysis

Built for developers familiar with IBM Power systems that are looking to leverage IBM's new PowerAI offering for machine learning.

By Rich Hagarty, Scott D'Angelo

## Intro

In this developer journey we will use a Jupyter notebook to showcase an example of machine learning with time series on IBM Power8 systems. The notebook will focus on evalulating the predictability of future financial market values in the "renewable energy" sector by examining related markets and sentiment detected in New York Times news articles.

When the reader has completed this journey, they will understand how to:

* Extract and format structured data from various external sources.
* Extract and format unstructured data and use IBM Watson cognitive services to data sentiment.
* Build and train Neural Networks.
* Display and share results in Jupyter notebooks.

The intended audience for this journey is application developers who need to efficiently build powerful deep learning applications, but who may not have an abundance of time or data science experience.

## Flow

![](https://github.com/IBM/powerai-notebook/blob/master/doc/source/images/architecture.png)

1. The developer loads the provided notebook, 1b which is run on a PowerAI system.
2. As the notebook is run, data is used from the "New York Times" and "Market Data".
3. The notebook also uses Watson Tone Analyzer.
4. Lastly, the notebook uses TensorFlow and Machine Learning to develop models and predictions.

## Included components

* [IBM Watson Natural Language Understanding](https://www.ibm.com/watson/developercloud/natural-language-understanding.html): A Bluemix service that can analyze text to extract meta-data from content such as concepts, entities, keywords, categories, sentiment, emotion, relations, semantic roles, using natural language understanding.

* [IBM Power AI](https://www.ibm.com/ms-en/marketplace/deep-learning-platform): A software platform that includes the most popular machine learning frameworks with IBM Power Systems.

* [IBM Power Systems](https://www-03.ibm.com/systems/power/): IBM Power Systems is IBM's Power Architecture-based server line, built with open technologies and designed for mission-critical applications.

* [Nimbix Cloud Computing Platform](https://www.nimbix.net/): An HPC & Cloud Supercomputing platform enabling engineers, scientists & developers, to build, compute, analyze, and scale simulations in the cloud

## Featured technologies

* [Data Science](https://medium.com/ibm-data-science-experience): An open-source web application that allows you to create and share documents that contain live code, equations, visualizations and explanatory text.

* [Tensorflow](https://www.tensorflow.org/): An open source software library for numerical computation using data flow graphs.