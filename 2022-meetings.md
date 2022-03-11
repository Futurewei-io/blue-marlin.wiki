**3/10/2022**

Moving code from apache back to Futurewei Github
- Having issues with apache. They think we should have better community. Temporally disable our account.  
- Using FW Github from now. ******@Xun Hu****** to initial it today so that team can upload code.
- Strategy: Try to find if there’s other open-source foundations we can join.

Use multiple GPU to train the model
-	Jimmy: Tested with 2/3/4/5/6/7/8GPU separately and its speed up in the results. **@Zhiqiang Lao** to expand the dataset to 500M and post the results on community.
-	Bimlesh: Data -> 517M, tested on 4 GPU, Time for training is around 50 min. Evaluation on test and train data is about 4-5 hours. With 1 GPU, one epoch was taking 7-8 hours and evaluation was taking around 20-24 hours.

DL Predictor
-	Bimlesh: result is showing 100% error rate in production environment. Need to find out the root cause. **@Zhentiwei** to provide the high level production statistics (dataset/enviornment/etc) for us to analyze and come out the possible solutions.

TBR
-	Tiwei: AID based forms. **@Xun Hu** to forward the schema to Reza. **@Reza Adibnia **to review it and make sure there’s no problem. Reza will do the deign based on it.
-	**@Zhentiwei** to provide Reza data(4M users, 90 days) ASAP. Reza will test it once the data provided. 
