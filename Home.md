# Starcraft II Replay Analysis

Built for developers familiar with Starcraft II that are looking to find interesting insights in replay analytics.

By Mark Sturdevant

## Intro

In this developer journey we will use Jupyter notebooks to analyze StarCraft II replays and extract interesting insights.

When the reader has completed this journey, they will understand how to:

* Create and run a Jupyter notebook in IBM's Data Science Experience (DSX).
* Use DSX Object Storage to access a replay file.
* Use sc2reader to load a replay into a Python object.
* Examine some of the basic replay information in the result.
* Parse the contest details into a usable object.
* Visualize the contest with Bokeh graphics.
* Store the processed replay in Cloudant.

The intended audience for this journey is application developers who need to efficiently build powerful deep learning applications, but who may not have an abundance of time or experience with data science.

## Flow

![](https://github.com/IBM/starcraft2-replay-analysis/blob/master/doc/source/images/architecture.png)

1. The developer loads the provided notebook on IBM's Data Science Experience platform.
2. Starcraft II replays are loaded into Bluemix's Object Storage.
3. The notebook analyzes the replays, pulling them from Bluemix's Object Storage.
4. Graphics are created using the Bokeh visualization library.
4. Lastly, the notebook uses a Cloudant NoSQL DB to store results and analysis.

## Included components

* [IBM Data Science Experience](https://www.ibm.com/bs-en/marketplace/data-science-experience): Analyze data using RStudio, Jupyter, and Python in a configured, collaborative environment that includes IBM value-adds, such as managed Spark.

* [Cloudant NoSQL DB](https://console.ng.bluemix.net/catalog/services/cloudant-nosql-db/?cm_sp=dw-bluemix-_-code-_-devcenter): Cloudant NoSQL DB is a fully managed data layer designed for modern web and mobile applications that leverages a flexible JSON schema.

* [Bluemix Object Storage](https://console.ng.bluemix.net/catalog/services/object-storage/?cm_sp=dw-bluemix-_-code-_-devcenter): A Bluemix service that provides an unstructured cloud data store to build and deliver cost effective apps and services with high reliability and fast speed to market.

## Featured technologies

* [Jupyter Notebooks](http://jupyter.org/): An open-source web application that allows you to create and share documents that contain live code, equations, visualizations and explanatory text.

* [sc2reader](http://sc2reader.readthedocs.io/en/latest/): A python library that extracts data from various [Starcraft II](http://us.battle.net/sc2/en/) resources to power tools and services for the SC2 community.

* [Bokeh](http://bokeh.pydata.org/): Bokeh is a Python interactive visualization library. It provides novel graphics with high-performance interactivity over very large or streaming datasets.
