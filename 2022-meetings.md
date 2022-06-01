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


**3/14/2022**

Checkpoints for checking the result:
1. Comparison between code in the production and the code on github -> any code changes
2. Check the configuration: -> configuration difference
   * Configuration.yml
   * hparam.py
3. What code do they use for prediction? Is it the same as what we have on Github? -> prediction method difference
4. What is the evaluation method to calculate the accuracy of the prediction? Does the error calculation include or exclude zero-traffic days? -> error computation difference
5. Is it possible to have the feeder files? -> potential root of the issue
6. Share with us the timeseries of some uckey with high error rate (mainly dense)
7. Some stats that we need:
   * Number of (dense, sparse)
   * Share with us slot-id level time series so we can check if there is a big difference in training and testing periods
   * what is the average traffic during train period and prediction period, how large is the difference?
   * Mean/median traffic as well as average time series
      1. Raw data
      2. Bad uckey removed data
      3. Dense uckeys, sparse uckeys and virtual uckeys after bad uckey removal
      4. Dense uckeys, sparse uckeys and virtual uckeys after denoising
   e. How they split the data (train_skip_first, train_window, predict_window, etc) and other configurable parameters

**3/24/2022**

Lookalike

* **@Jimmy** to submit TF2 code ASAP.
* **@Faezeh** to prepare trainer 2 report. 
* **@Tiwei\Xun** to chat offline for direction. 

DL Predictor

* **@Tiwei** to get log data (80 days) by 3/31.
* **@Jimmy** to help India team resolve problem in production environment.

TBR

* **@Tiwei** to get data by 4/15.

**3/31/2022**

Lookalike

* **@Tiwei** sponsor to provide interface doc by Apr 8. Once receive it, do analysis to see if modify is required.
* Working on two open issues:
  * **@Jimmy** to add tfrecords interface for trainer2. Due is Apr 8.
  * **@3rd party team** is working on 'Deployment slow' issue. 1M data -> 50min.

DL Predictor

* **@Tiwei** need 4 more days for splitting data.
* **@Jimmy** continue to help India team resolve problem in production environment.

TBR

* **@Tiwei** to get data by 4/15.

**4/7/2022**

Lookalike
* It will take 3-4 weeks to modify for integration with new platform.
* Testing TF2 with Horovod and see the result in next meeting.

DL Predictor
* **@Tiwei** need 1 more week to receive data.
* **@Reze** to add data detection, alert, correction in outlier. Due is TBD.

TBR
* Will check in next meeting if data can be ready by 4/15.

Open Community
* **@Reze** to create release branch under FW.

**6/1/2022**

Lookalike: Tiwei to share TF2/Horovod conclusion doc

DLPredictor: Try to complete the training and testing part by June 18th

Optimizer: Jimmy to provide the fields. Require to add the timestamp.