# Welcome to the Yield Revealed wiki!
<p style="white-space: nowrap;">
 <img src="https://i.imgur.com/KSr8MqX.png" width="40%">
 <img src="https://i.imgur.com/SZcidXG.png" width="40%">
</p>

## Description
Yield Revealed is a tool that forecasts possible agricultural production outcomes using prediction model which was specifically trained for doing this.
Based on features like crop type and rainfall levels, it aims to find the most likely seasonal outcome.

## General Info
Dataset I made and used for models training is published [here](https://www.kaggle.com/datasets/cccodelao/indian-agriculture-and-rainfall-data-1998-2017).<br>
Random Forest model, which is currently being used for making decisions, achieved the following results:
|Accuracy           | Precision          | Recall             | F1                |
|-------------------|--------------------|--------------------|-------------------|
|0.7485207100591716 | 0.7617791179796457 | 0.9382544103992572 | 0.8408570834200125|

↑ This implies that predictions may not be accurate all the time and it is **not recommended to rely on this tool entirely**, especially if you are using it for serious purposes.
