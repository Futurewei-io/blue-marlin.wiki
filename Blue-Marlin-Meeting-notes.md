**1/28/2020:**
* Introduction - overview
  - pipeline
  - model
* Data preparation
  - Data structure
    - FACTDATA
  - upload the new data to Koggle 
* Follow up meeting next week


**5/28/2020:**

**Section I:  What items are discussed.**
1)	FACTDATA analysis review – Helen ( based on 4 months data )
2)	Model discuss – Jimmy (design presentation)
  - Change from hourly based to daily based.
  - Add pre-processing and post-processing.
  - Compare Linear Regression vs Deep Learning (this one is not scheduled but discussed more).
3)	Log data briefing – Bob (Is it good or not, for how long, what extra do we need from dataset?)
4)	DL-predictor release plan – Reza (within two weeks)

**Section II: What are the conclusions.**
1)	FACTDATA analysis review – Helen ( based on 4 months data )

2)	Model discuss – Jimmy (design presentation)
  - Change from hourly based to daily based
  - Add pre-processing and post-processing
  - Compare Linear Regression vs Deep Learning (this one is not scheduled but discussed more).

3)	Log data briefing – Bob (Is it good or not, for how long, what extra do we need from dataset owner?)

4)	DL-predictor release plan – Reza (within two weeks)

**Section III:  What are the actions and owners.**
1)	Action 1: share the fact data analysis report with HQ and India team.  - done
2)	Action 2: pre-process and post-process the data and logic for dl model. - US team
3)	Action 3: save logs data to hive tables and make some analysis on demand. - Bob
4)	Action 4: introduce more on dl-predictor and dl model to India team. - Jimmy

**6/4/2020:**

**Section I:  What items are discussed.**
1)	About Tian ge’s email on the change of region ids. Helen shared the analysis.
2)	About removing the price model(tag) from the ads(uckeys). Sarit posted a discovery.
3)	About the status of pre-processing and post-processing. Reza shared the weekly plan.
4)	About the dl model. Jimmy shared the details in dl model.


**Section II: What are the conclusions.**
1)	FACTDATA is changed after 2/9/2020
2)	Removing Price Tag will help model with less sparse data
3)	Plan to release the processing and model next week.
4)	We will separate training session on DL models.

**Section III:  What are the actions and owners.**
1) Last Actions:
  - Action 1: Share the fact data analysis report with HQ and India team. - Owner: Helen & Xun. Done.
  - Action 2: Pre-process and post-process the data and logic for dl model. - Owner: The US team. On-going.
  - Action 3: Save logs data to hive tables and make some analysis on demand. - Owner: Bob. Done.
  - Action 4: Introduce more details of dl-predictor and dl model to India team. - Owner: Jimmy. Done and Continue.
       
2) New Actions:
  - Action 1: Do further data analysis based on the change of region ids.  - Owner: Helen. 
  - Action 2: Pre-process and post-process the data and logic for dl model. - Owner: The US team.
  - Action 3: Try to remove price tag CPM, CPC from the uckeys and do analysis. - Owner: The India team.
  - Action 4: Introduce more details of dl model to India team. - Owner: Jimmy. 
  - Action 5: About the CPM, CPC, send a requirement to Xun. - Owner: Tian ge.

**6/11/2020:**

**Section I:  What items are discussed.**
1)	Current status report
2)	India team analysis discuss (https://github.com/Futurewei-io/blue-marlin/issues/45)

**Section II: Actions and owners**
1)	Do further data analysis based on the change of region ids - Helen
2)	Pre-process and post-process the data and logic for dl model. - The US team
3)	Try to remove price tag CPM, CPC from the uckeys and do analysis. - India team

**6/18/2020:**
**Section I:  What items are discussed.**
1)	Log file clarificattion
2)	New dl-predictor model release
3)	Idea on how to handle sparse dataset

**6/25/2020:**

**Section I:  What items are discussed.**
1)	ASF incubation update
2)	model testing on large dataset
3)	Dl-predictor release plan - end of June

**7/9/2020:**

**Section I:  What items are discussed.**
1)	DIN model with log data
2)	IMS for bidding ads or guarantee ads
3)	model comparison - boost gradient vs. forest tree  
4)	dl-predictor release next week (7/16/2020)
  
**7/16/2020:**

**Section I:  What items are discussed.**
1)	dl-predictor is released 

**7/30/2020:**

**Section I:  What items are discussed.**
1)	Verification of dl-predictor is done, the result is very positive, it is much better than LR and boost gradient.
2)	Discussed more on pre/post processing

**8/6/2020:**

**Section I:  What items are discussed.**
1)	Discussed the importance of stable slot-id.
2)	Discuss the way to config the setting based on statistic analysis.

**8/13/2020:**

**Section I:  What items are discussed.**
1)	Discussed the importance of stable slot-id.
2)	Discuss the way to config the setting based on statistic analysis.

**8/20/2020:**

**Section I:  What items are discussed.**
1)	Discussed dl-predictor's performance.

**8/27/2020:**

**Section I:  What items are discussed.**
1)	Discussed dl-predictor's performance based on new slot-id data.

**9/10/2020:**

**Section I:  What items are discussed.**
1)	Discussed dl-predictor's performance based on new slot-id data.

**1/12/2021:**

**Section I:  What items are discussed.**
1)	Discussed Look-ALike model design based on DIN model


**5/11/2021:**

**Section I:  What items are discussed.**
1)	Discussed the error rate issue reported by 3rd party.
2)	Reviewed the data pipeline code 

**5/18/2021:**

**Section I:  What items are discussed.**
1)	discussed the error rate issue reported by 3rd party.


**5/25/2021:**

**Section I:  What items are discussed.**
1)	Discussed dl-predictor's performance based on new pipeline configuration.
2)	Reviewed the data generated by Jimmy

**6/1/2021:**

**Section I:  What items are discussed.**
1) Discussed the options to tune the performance
  - Group Non-dense UCdocs based AuUnit IDs.
  - Setup threshold on traffic (mean of traffic x 10%) 

**6/8/2021:**

**Section I:  What items are discussed.**
1) Discussed the options to tune the performance and showed the US performance data
  - Group Non-dense UCdocs based AuUnit IDs.
  - Setup threshold on traffic (mean of traffic x 10%) 
2) Asked HW to provide the dataset for US team
  - LookALike model dataset.
  - Dl-predictor model dataset

**6/15/2021:**

**Section I:  What items are discussed.**
1) Release plan for US team : DL-predictor (within 2 weeks) 
2) Multi-GPU support (within this week)
3) Asked HW to provide the dataset for US team
  - LookALike model dataset.
  - Dl-predictor model dataset

**6/22/2021:**

**Section I:  What items are discussed.**
1) Release plan for US team : DL-predictor (within 1 week) 
2) Multi-GPU support document review 
3) Asked HW to provide the dataset for US team
  - LookALike model dataset.
  - Dl-predictor model dataset

**8/1/2021:**

**Section I:  What items are discussed.**
1) Discussed the new model configuration, instead of T+V+P+F, the dataset will be T+V+F only.
2) US team will validate the new model and 3rd party team plans to do it as well.

**8/2/2021 - 8/27/21:**

**Section I:  What items are discussed.**
Daily standup:
1) Discussed the issue in DL-predictor production environment.
2) Need large dataset for US team to train the model.

**9/1/2021 - 9/31/21: on every Monday, Wed. and Friday**

**Section I:  What items are discussed.**
Bi-Daily standup:
1) Discussed the issue in DL-predictor production environment.
2) Reviewed the design of Booking algorithm in DL-predictor.
3) Discussed the performance issue of LookALike model.

**10/04/2021:**

**Section I:  What items are discussed.**
1) DLPredictor model merges with only IPL mapping.
2) 3rd party needs to create a similar environment to train the model.


**10/08/2021:**

**Section I:  What items are discussed.**
1) DLPredictor model trainer error for both difference mapping scenarios.
2) 3rd party needs to create a similar environment to train the model.
3) We discussed lookalike model results.
 

**10/20/2021:**

**Section I:  What items are discussed.**
1) DLPredictor model trainer input data. 
2) Lookalike application 3rd party experiments with GPU. It is asked to commit the experimental code.


**10/22/2021:**

**Section I:  What items are discussed.**
1) DLPredictor model trainer results using complete mapping with no reverse traffic distribution.
2) Lookalike application 3rd party presentation on experiments with GPU.


**10/29/2021:**

**Section I:  What items are discussed.**
1) DLPredictor model trainer results shared with both mappings of IPL and residency.
2) DLPredictor input data inspection.
3) DLPredictor experiments with smaller input (uckey) dimensions.


**11/12/2021:**

**Section I:  What items are discussed.**
1) DLPredictor input data verification, size, and format.


**11/16/2021:**

**Section I:  What items are discussed.**
1) DLPredictor pipeline execution results are verified.
2) Lookalike model faiss implementation is discussed.



**11/18/2021:**

**Section I:  What items are discussed.**
1) DLPredictor pipeline execution checkpoints are inspected and it seems they are not correct. There is not enough traffic in train-ready and the cluster ratio is wrong.

  
**11/23/2021:**

**Section I:  What items are discussed.**
1) DLPredictor results for a dataset are shared and explained.


**11/30/2021:**

**Section I:  What items are discussed.**
1) The accuracy of DLPredictor results for a dataset is discussed.


**12/02/2021:**

**Section I:  What items are discussed.**
1) The accuracy of DLPredictor results for a dataset is discussed. Seems the predictor errors are higher than expected. We need to know why.


**12/07/2021:**

**Section I:  What items are discussed.**
1) The accuracy of DLPredictor results for a dataset is discussed. We are going to focus on one (uckey,price-cat,day) to see why there is a difference between 2 trained models with one dataset.


**12/09/2021:**

**Section I:  What items are discussed.**
1) The accuracy of DLPredictor results for a dataset is discussed. It seems that the input data to train the model was not sufficient.
