1/28/2020:
* Introduction - overview
  - pipeline
  - model
* Data preparation
  - Data structure
    - FACTDATA
  - upload the new data to Koggle 
* Follow up meeting next week

5/28/2020:

Section I:  What items are discussed.
1)	FACTDATA analysis review – Helen ( based on 4 months data )
2)	Model discuss – Jimmy (design presentation)
a.	Change from hourly based to daily based.
b.	Add pre-processing and post-processing.
c.	Compare Linear Regression vs Deep Learning (this one is not scheduled but discussed more).
3)	Log data briefing – Bob (Is it good or not, for how long, what extra do we need from dataset?)
4)	DL-predictor release plan – Reza (within two weeks)

Section II: What are the conclusions.
1)	FACTDATA analysis review – Helen ( based on 4 months data )
Tiange: Can you share those factdata analysis reports to us?
Conclusion: Need Xun’s permission. If Xun permitted, the reports will be shared on GitHub.
Reze: Can you show the top 10 uckeys’ ratios of impressions, and those top 10 uckeys take very high percentages of traffic.
Conclusion: Those top 10 uckeys takes most of the traffic (1 uckey takes 0.95%) and the region ids are in small north-eastern cities.
Question: Why those north-eastern cities in China take most of the traffic?
Conclusion: Might be that based on Bob’s search, the people in north-eastern cities prefer to use Huawei phones which won’t be frozen in the cold weather.

2)	Model discuss – Jimmy (design presentation)
a.	Change from hourly based to daily based
Conclusion: Use daily traffic rather than hourly impressions to train the model and make predictions. For those sparse uckeys, group them as one uckey and add their hourly counts up for daily predictions.
b.	Add pre-processing and post-processing
Conclusion: Group sparse uckeys as one uckey, agg their counts data, and calculate the distributions for pre-processing. After the processing, distribute the counts to each sparse uckey based on the predictions and associated distributions.
c.	Compare Linear Regression vs Deep Learning (this one is not scheduled but discussed more).
Sarit Pati Goswami: Do we have the linear regression model and code implemented in our project?
Conclusion: The linear regression model is implemented in our project. But the LR model has some limits. The LR model is based on each uckey and it is not flexible enough to support special holidays. 
Asheesh: I want to share some findings on DL model, and it seems the linear regression model has smaller errors with that defined error formular.
Conclusion: That formular is correct. It’s about the pre-processing and post-processing. The linear regression has some limits comparing to dl model. The stability of the dl model would be promoted after the pre-processing and post-processing executed.

3)	Log data briefing – Bob (Is it good or not, for how long, what extra do we need from HQ?)
Bob: Tiange, can you help to confirm the logs data that is good or not?
Conclusion: Based on Tiange’s feedback and overview, the logs data are good to go.
Xun: How about the date ranges, how many months?
Conclusion: The dates are ranged around six months on the click logs and nine months on the show logs.
Xun: We may generate the fact data based on the logs data?
Conclusion: That’s possible.

4)	DL-predictor release plan – Reza (within two weeks)
Conclusion: The team started working on the plan for the DL-predictor release within two weeks.

Section III:  What are the actions and owners.
1)	Action 1: share the fact data analysis report with HQ and India team. 
Owner: Helen & Xun.
2)	Action 2: pre-process and post-process the data and logic for dl model.
Owner: The US team.
3)	Action 3: save logs data to hive tables and make some analysis on demand.
Owner: Bob.
4)	Action 4: introduce more on dl-predictor and dl model to India team.
Owner: Jimmy.

