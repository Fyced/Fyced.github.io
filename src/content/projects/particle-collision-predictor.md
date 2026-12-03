---
title: Particle Collision Predictor
order: 5
year: 2026
tags: [Data Analysis, Physics, Machine Learning]
status: active
summary: Building a model which given a set of data about collisions of atoms, it can give a probability of that collision being a Higgs Boson.
featured: false         #optional
beforeWebsite: false    #optional
links:
  github: https://github.com/Fyced/Particle-Collision-Model/
---

## Overview

This is a project which I'm building with other 2 friends where we want to build a ML model that outputs the probability of a collision being a Higgs Boson, given a set of data from those collisions.

The data which we will use for training and testing is given by the CERN open data. Specifically, we are using the dataset of ATLAS Open Data 13 TeV samples which was published in 2020. We are using those data of 4 leptons with real collisions and Monte Carlo simulations. Though it is in its early stages we want to make a model which can predict accurately, but being realistic, the probability of that collision to be a Higgs Boson. Possibly we will try to also extend this project into quantum computing to learn more about the subject by means of making the predictor with this technology and comparing results, which probably won't be in favor of the quantum optimization.


## Motivation

## Architecture
Currently in our early stage we are thinking about making a 4 staged Python pipeline. The first one will be a script aimed at downloading the dataset from the CERN Open Data, which gives 3 types of data classified into different folders: Collision data, signal and background. Data contains the data of the real collisions recorded on 2016, signal contains the data of the simulations and background contains other data like ZZ, Z+jets, simulated pairs of quarks. All those data is in .root format, which we will talk about in the next stage

Our second stage will aim at convert that .root data into data usable for our model. A ROOT archive can be explained as a dataset just like a CSV but in a different format. The reason a CSV format cannot be used here, as far as I'm concerned, is because the number of collisions is variable and therefore it needs different number of columns from 0 to many which simply is not meant to be CSV. Therefore the ROOT format is used, which can be thought as a tree, and each atribute is a leaf of that tree. Therefore, our aim with the second stage is to input those ROOT archives and turn them into something that our model can use. Currently it is where we are.

The third stage is meant to be the training of the model and the fourth one, which for the moment is optional, is to build a UI to see clearly and prettier our results.

## Results

## Challenges & lessons
Our first challenge is to transform those ROOT archives into usable information for our model. We are currently working on it.

Our second challenge, at least for me, was to decide which channels to use in order to predict a Higgs Boson due to the loss of some data like neutrinos. So far I have decided to use the 2 photons and 4 leptons channel, which represents approximately the 3% of the collisions but for the moment is the best decision.

## Bibliography
