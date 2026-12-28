# Predicting Professional *League of Legends* Matches
An academic project done as part of the final for MSCS 335: Machine Learning, a course from the University of Wisconsin-Stout Polytechnic during the Spring 2026 semester.

**Original Contributors**: Carter Close, Liam Bouwman, Taven Hatleli

This repository is a personal repository for record-keeping and display purposes. Minimal changes will be made to any files.

My contributions to the project include exploratory data analysis, developing all models for logistic regression and neural networks, 
and writing a significant amount of the final paper and presentation. 
Other people's contributions to the main Jupyter notebook are listed in the header of their respective sections. 

## Overview
As esports grow nationally and globally in popularity, so do the communities associated with
them. Many events also contain significant prize pools for winners. As a result, the optimization of professional competition
is at an all-time high. Our research, based on 2025 match data collected by Riot Games, 
the creators of *League of Legends*, seeks to improve optimization of game strategy by predicting results of matches.

We selected the following models in our research:
- Logistic Regression
- Decision Trees
- Random Forests
- K-Nearest Neighbors
- Neural Networks

In *League of Legends*, there are both team and personal objectives, all of which contribute to the result of the game. 
Using the coefficients and feature importance of our models, we found that
team objectives are more decisive and lead to greater success in the 2025 strategy of the game. This
means more victories were achieved by teams who were leading in team objectives as opposed to solo or
personal objectives, though several major limitations exist. 

## Requirements
Requirements for running the model locally are listed in requirements.txt, an included file in the repository. 
In general, any modern distribution of Python (3.10+) will work as a base, with the standard machine learning packages as additional requirements. 
