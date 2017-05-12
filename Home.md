# Short Name

Analyze Starcraft 2 Replays with Jupyter Notebooks

# Short Description

Analyze and create data visualizations for Starcraft 2 Replays with IBM's Data Science Experience

# Offering Type

Cognitive

## Introduction

Built for developers familiar with Starcraft 2 that are looking to find interesting insights in replay analytics, and for professional players looking to improve their gameplay. This journey will make use of IBM's Data Science Experience platform, teach the reader about in data visualizations with Jupyter Notebooks, and methods for analyzing Starcraft 2 data.

# Author

By Mark Sturdevant

## Links
* Code: https://github.com/IBM/starcraft2-replay-analysis
* Demo: N/A
* Video: https://www.youtube.com/watch?v=iKToQpJZIL0&t=920s

## Intro

Starcraft 2 is a real-time strategy video game that has over 240k active players worldwide, with numerous competitions worldwide. In this developer journey we will use Jupyter notebooks to analyze StarCraft 2 replays, create data visualizations based on player activity and extract interesting insights about the winner and loser of the match.

When the reader has completed this journey, they will understand how to:

* Create and run a Jupyter notebook in IBM's Data Science Experience (DSX).
* Use DSX Object Storage to access a replay file.
* Use sc2reader to load a replay into a Python object.
* Examine some of the basic replay information in the result.
* Parse the contest details into a usable object.
* Visualize the contest with Bokeh graphics.
* Store the processed replay in Cloudant.

# Flow

![](https://github.com/IBM/starcraft2-replay-analysis/blob/master/doc/source/images/architecture.png)

1. The developer loads the provided notebook on IBM's Data Science Experience platform.
2. Starcraft 2 replays are loaded into Bluemix's Object Storage.
3. The notebook analyzes the replays, pulling them from Bluemix's Object Storage.
4. Lastly, the notebook uses a Cloudant NoSQL DB to store results and analysis.

# Included components

* [IBM Data Science Experience](https://www.ibm.com/bs-en/marketplace/data-science-experience): Analyze data using RStudio, Jupyter, and Python in a configured, collaborative environment that includes IBM value-adds, such as managed Spark.

* [Cloudant NoSQL DB](https://console.ng.bluemix.net/catalog/services/cloudant-nosql-db/?cm_sp=dw-bluemix-_-code-_-devcenter): Cloudant NoSQL DB is a fully managed data layer designed for modern web and mobile applications that leverages a flexible JSON schema.

* [Bluemix Object Storage](https://console.ng.bluemix.net/catalog/services/object-storage/?cm_sp=dw-bluemix-_-code-_-devcenter): A Bluemix service that provides an unstructured cloud data store to build and deliver cost effective apps and services with high reliability and fast speed to market.

## Featured technologies

* [Jupyter Notebooks](http://jupyter.org/): An open-source web application that allows you to create and share documents that contain live code, equations, visualizations and explanatory text.

# Blog

(available at: https://developer.ibm.com/code/?p=3035&preview=true)

It comes with no surprise that studies show that more than 70% of American households [play video games](http://www.joystickdivision.com/2011/07/72_percent_of_american_househo.php). Even more, there are 1.8 billion gamers [around the world](http://www.theesa.com/wp-content/uploads/2015/04/ESA-Essential-Facts-2015.pdf). While it’s hard to explain their appeal, it has been argued that video games fill a human void that our world is unable to satisfy: they reward us in ways that reality does not. 

Since we live in a data-driven world (in addition to a world filled with gamers), IBM is excited to share our latest developer journey that allows you to analyze and visualize YOUR Starcraft 2 replays using IBM’s Data Science Experience. Starcraft 2 is a real-time strategy video game that is reported to have over 240k active players worldwide in April 2017, and at any given time can have up to 60k active players. 

Get started with our [Starcraft 2 Replay Analytics Journey](https://github.com/IBM/starcraft-replay-analytics) today. You’ll find code, step-by-step instructions, architecture diagrams, and more!

# Links

* [sc2reader](http://sc2reader.readthedocs.io/en/latest/): A python library that extracts data from various Starcraft 2 resources to power tools and services for the SC2 community.

* [Bokeh](http://bokeh.pydata.org/): Bokeh is a Python interactive visualization library. It provides novel graphics with high-performance interactivity over very large or streaming datasets.

* [StarCraft 2](http://us.battle.net/sc2/en/): StarCraft 2 is a military science fiction real-time strategy video game developed and published by Blizzard Entertainment.
