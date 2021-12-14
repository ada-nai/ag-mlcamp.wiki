# Problem Description 
Banks run into losses when a customer doesn't pay their loans on time. Because of this, every year, banks have losses in crores, and this also impacts the country's economic growth to a large extent.The objective of the problem is to predict if a person will be a loan defaulter or not, given various attributes such as funded amount, location, loan, balance, etc. 

[Project repository](https://github.com/ada-nai/loan-default) for reference

***
# Data Attributes  

        Train.csv - 67463 rows x 35 columns (Includes target column as Loan Status)

                ID: unique ID of representative
                Loan Amount: loan amount applied
                Funded Amount:loan amount funded
                Funded Amount Investor: loan amount approved by the investors
                Term: term of loan (in months)
                Batch Enrolled: batch numbers to representatives
                Interest Rate: interest rate (%) on loan
                Grade: grade by the bank
                Sub Grade: sub-grade by the bank
                Employment Duration: duration
                Home Ownership: Owner ship of home
                Verification Status: Income verification by the bank
                Payment Plan: if any payment plan has started against loan
                Loan Title: loan title provided
                Debit to Income: ratio of representative's total monthly debt repayment divided by self reported monthly income excluding mortgage
                Delinquency - two years: number of 30+ days delinquency in past 2 years
                Inquires - six months: total number of inquiries in last 6 months
                Open Account: number of open credit line in representative's credit line
                Public Record: number of derogatory public records
                Revolving Balance: total credit revolving balance
                Revolving Utilities: amount of credit a representative is using relative to revolving_balance
                Total Accounts: total number of credit lines available in representatives credit line
                Initial List Status: unique listing status of the loan - W(Waiting), F(Forwarded)
                Total Received Interest: total interest received till date
                Total Received Late Fee: total late fee received till date
                Recoveries: post charge off gross recovery
                Collection Recovery Fee: post charge off collection fee
                Collection 12 months Medical: total collections in last 12 months excluding medical collections
                Application Type: indicates when the representative is an individual or joint
                Last week Pay: indicates how long (in weeks) a representative has paid EMI after batch enrolled
                Accounts Delinquent: number of accounts on which the representative is delinquent
                Total Collection Amount: total collection amount ever owed
                Total Current Balance: total current balance from all accounts
                Total Revolving Credit Limit: total revolving credit limit
                Loan Status: 1 = Defaulter, 0 = Non Defaulters

        Test.csv - 28913 rows x 34 columns(Includes target column as Loan Status)


***

# Data and Analysis

* The data provided comprises of train and test sets
* The training dataset consists of 67,463 records while the testing dataset has 28,913 records  
* The features initially included in the dataset are 35
* The data attribute description is mentioned below: 
 

* Analysis of the data can be viewed in the notebook attached: [loan_default_eda.ipynb](https://github.com/ada-nai/loan-default/blob/master/eda_nb.ipynb)

## Viewing Notebook
* The notebook can be run on the cloud:
   * EDA notebook: [![nbviewer](https://raw.githubusercontent.com/jupyter/design/master/logos/Badges/nbviewer_badge.svg)](https://nbviewer.org/github/ada-nai/loan-default/blob/master/eda_nb.ipynb)  

   * Training notebook: [![nbviewer](https://raw.githubusercontent.com/jupyter/design/master/logos/Badges/nbviewer_badge.svg)](https://nbviewer.org/github/ada-nai/loan-default/blob/master/train.ipynb)  
 
* To run the notebook on your local machine, you need to install [Jupyter](https://jupyter.org/install) in your environment. It can be installed using pipenv (see demonstration below)
***


# Setting up locally
* Ensure you have [git](https://git-scm.com/downloads) installed and configured
* In your machine, create a directory:  
```
mkdir loan-default
```
```
cd loan-default 
```

* Clone the repository
```
git clone https://github.com/ada-nai/loan-default.git
```
***


# Model Training
* The data was pre-processed. I performed feature selection on numerical features using mutual info 
* The training set was imbalanced, so I used an undersampling(RandomUnderSampling)-oversampling(SMOTE) technique to improve performance of the models
* Different models were used to train the data and evaluate performance 
   * [Logistic Regression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegressionCV)
   * [Random Forests](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestRegressor.html?highlight=randomforestregressor#sklearn.ensemble.RandomForestRegressor)
   * [Baseline Neural Network](https://keras.io/api/models/model/)
   * [XGBoost](xgboost.readthedocs.io/)

* Hyperparameter tuning was also performed to yield better results, using [RandomizedSearchCV](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.RandomizedSearchCV.html)
* Kindly view the [notebook](https://nbviewer.org/github/ada-nai/loan-default/blob/master/train.ipynb) for more details
* The best performing model on the test set was XGBoost (log-loss: 0.59), which was then used for the deployment
***



# Exporting notebook to script
*  The training of the model is converted to a script to train the model for further use
*  Objects/utilities that are required further for inference are exported/output from this script. These include:
1. `model.bin`: Includes the model object on which train data is fit
2. `dv.bin`: Includes the `DictVectorizer` object for OneHotEncoding categorical variables
* While the bin files are already present in the repository, you could export it yourself by running:  
```
python train.py
```

***



# Depedency management 
* The dependencies are managed using `pipenv` 
* The required packages can be installed as follows:  
1. Navigate to root project directory  
```
cd loan-default
```
2. Install `pipenv` if not done yet  
```
pip install pipenv
```
3. Install the dependencies using the `Pipfile`
```
pipenv install
```  
4. To activate the shell  
```
pipenv shell
```

The required packages should be installed now. We can use these packages in the `predict.py` file to import utilities and make predictions


***


# Creating endpoint (local)
* Once the utilities are ready to be used for inference in the `predict` script
* Once the web server is functioning, it can be used to serve requests posted to the endpoint
* To run the script using `Flask` only, run: 
```
python predict.py
```

***

# Testing endpoint
* The endpoint can be tested using [Postman](https://www.postman.com/downloads/). Download the desktop app
* Run the web server as mentioned in the steps above
* Send a POST request as follows:  
1. Request Type:  
```
 POST
```
2. Request URL: 
```
http://0.0.0.0:5502/predict
```
3. Body tab:    
* Body: `raw`  
* Content-Type (from the dropdown): `JSON`  
4. Body content:  
* The `test_sample.json` file has a few samples that could be pasted to the body field
* The below sample JSON object can also be used as body to make predictions
```
[
   [{"id":21977194,"loan_amount":5141,"funded_amount":15872,"funded_amount_investor":12134.38364,"term":58,"batch_enrolled":"BAT4136152","interest_rate":10.67042357,"grade":"C","sub_grade":"E1","property":"MORTGAGE","emp_duration":60785.23524,"verification_status":"Verified","payment_plan":"n","loan_title":"credit_card_refinancing","debt_to_income":26.5838177,"delinquency_-_two_years":0,"inquires_-_six_months":0,"open_account":13,"public_record":0,"revolving_balance":7703,"revolving_utilities":63.72540185,"total_accounts":6,"initial_list_status":"w","total_received_interest":3937.31433,"total_received_late_fee":0.031036998,"recoveries":0.502218393,"collection_recovery_fee":0.808378212,"collection_12_months_medical":0,"application_type":"INDIVIDUAL","last_week_pay":48,"accounts_delinquent":0,"total_collection_amount":1723,"total_current_balance":243063,"total_revolving_credit_limit":19600,"loan_status":1},{"id":32010352,"loan_amount":5014,"funded_amount":21616,"funded_amount_investor":17287.47078,"term":59,"batch_enrolled":"BAT5341619","interest_rate":16.97932638,"grade":"D","sub_grade":"D1","property":"MORTGAGE","emp_duration":33635.16693,"verification_status":"Source Verified","payment_plan":"n","loan_title":"refi","debt_to_income":30.75067785,"delinquency_-_two_years":1,"inquires_-_six_months":0,"open_account":10,"public_record":0,"revolving_balance":12290,"revolving_utilities":51.72013836,"total_accounts":16,"initial_list_status":"f","total_received_interest":1172.177678,"total_received_late_fee":0.001811348,"recoveries":1.179168664,"collection_recovery_fee":0.178835495,"collection_12_months_medical":0,"application_type":"INDIVIDUAL","last_week_pay":56,"accounts_delinquent":0,"total_collection_amount":22,"total_current_balance":262578,"total_revolving_credit_limit":15071,"loan_status":1},{"id":59836347,"loan_amount":6279,"funded_amount":4725,"funded_amount_investor":8119.157796,"term":59,"batch_enrolled":"BAT2136391","interest_rate":11.4832206,"grade":"C","sub_grade":"G3","property":"MORTGAGE","emp_duration":66411.51062,"verification_status":"Verified","payment_plan":"n","loan_title":"debt_consolidation","debt_to_income":13.23541128,"delinquency_-_two_years":1,"inquires_-_six_months":0,"open_account":13,"public_record":0,"revolving_balance":8311,"revolving_utilities":21.88670075,"total_accounts":7,"initial_list_status":"f","total_received_interest":27.20763378,"total_received_late_fee":0.116659881,"recoveries":4.569742149,"collection_recovery_fee":1.133278136,"collection_12_months_medical":0,"application_type":"INDIVIDUAL","last_week_pay":53,"accounts_delinquent":0,"total_collection_amount":10,"total_current_balance":212128,"total_revolving_credit_limit":7447,"loan_status":1},{"id":62500766,"loan_amount":4069,"funded_amount":11069,"funded_amount_investor":10527.20625,"term":59,"batch_enrolled":"BAT5714674","interest_rate":12.30154185,"grade":"E","sub_grade":"C4","property":"MORTGAGE","emp_duration":114105.0632,"verification_status":"Not Verified","payment_plan":"n","loan_title":"debt_consolidation","debt_to_income":19.69850277,"delinquency_-_two_years":0,"inquires_-_six_months":0,"open_account":8,"public_record":0,"revolving_balance":2697,"revolving_utilities":59.7747014,"total_accounts":19,"initial_list_status":"f","total_received_interest":284.0153702,"total_received_late_fee":0.004479979,"recoveries":1.768106071,"collection_recovery_fee":0.557807476,"collection_12_months_medical":0,"application_type":"INDIVIDUAL","last_week_pay":41,"accounts_delinquent":0,"total_collection_amount":20,"total_current_balance":143014,"total_revolving_credit_limit":7017,"loan_status":1},{"id":35650974,"loan_amount":5196,"funded_amount":34822,"funded_amount_investor":12825.05211,"term":58,"batch_enrolled":"BAT2558388","interest_rate":6.588706804,"grade":"C","sub_grade":"C3","property":"MORTGAGE","emp_duration":60870.9141,"verification_status":"Verified","payment_plan":"n","loan_title":"credit_card_refinancing","debt_to_income":24.1426007,"delinquency_-_two_years":0,"inquires_-_six_months":0,"open_account":17,"public_record":0,"revolving_balance":472,"revolving_utilities":56.87785167,"total_accounts":21,"initial_list_status":"w","total_received_interest":2065.765067,"total_received_late_fee":0.006839456,"recoveries":1.982656783,"collection_recovery_fee":1.400615422,"collection_12_months_medical":0,"application_type":"INDIVIDUAL","last_week_pay":110,"accounts_delinquent":0,"total_collection_amount":48,"total_current_balance":194409,"total_revolving_credit_limit":19918,"loan_status":1},{"id":4812352,"loan_amount":28885,"funded_amount":18354,"funded_amount_investor":10126.8262,"term":59,"batch_enrolled":"BAT1586599","interest_rate":8.482467693,"grade":"B","sub_grade":"F2","property":"MORTGAGE","emp_duration":90438.49815,"verification_status":"Source Verified","payment_plan":"n","loan_title":"credit_card_refinancing","debt_to_income":24.6041523,"delinquency_-_two_years":0,"inquires_-_six_months":0,"open_account":9,"public_record":0,"revolving_balance":6426,"revolving_utilities":46.82933367,"total_accounts":4,"initial_list_status":"w","total_received_interest":2855.220154,"total_received_late_fee":0.016127224,"recoveries":4.029230869,"collection_recovery_fee":1.069322579,"collection_12_months_medical":0,"application_type":"INDIVIDUAL","last_week_pay":55,"accounts_delinquent":0,"total_collection_amount":24,"total_current_balance":10252,"total_revolving_credit_limit":23361,"loan_status":1},{"id":2988889,"loan_amount":31280,"funded_amount":8433,"funded_amount_investor":10543.78017,"term":58,"batch_enrolled":"BAT2522922","interest_rate":11.78979936,"grade":"B","sub_grade":"B2","property":"RENT","emp_duration":99098.09496,"verification_status":"Source Verified","payment_plan":"n","loan_title":"debt_consolidation","debt_to_income":23.69445998,"delinquency_-_two_years":1,"inquires_-_six_months":0,"open_account":11,"public_record":0,"revolving_balance":2538,"revolving_utilities":81.5010471,"total_accounts":18,"initial_list_status":"f","total_received_interest":2941.091317,"total_received_late_fee":0.014412583,"recoveries":3.328272564,"collection_recovery_fee":0.319701443,"collection_12_months_medical":0,"application_type":"INDIVIDUAL","last_week_pay":76,"accounts_delinquent":0,"total_collection_amount":49,"total_current_balance":23159,"total_revolving_credit_limit":51506,"loan_status":1},{"id":6520170,"loan_amount":15182,"funded_amount":22229,"funded_amount_investor":11420.4993,"term":59,"batch_enrolled":"BAT2575549","interest_rate":15.15916532,"grade":"F","sub_grade":"B2","property":"OWN","emp_duration":100049.2869,"verification_status":"Source Verified","payment_plan":"n","loan_title":"credit_card_consolidation","debt_to_income":24.78270016,"delinquency_-_two_years":0,"inquires_-_six_months":1,"open_account":11,"public_record":0,"revolving_balance":3781,"revolving_utilities":84.99427322,"total_accounts":47,"initial_list_status":"w","total_received_interest":232.3765593,"total_received_late_fee":0.008883037,"recoveries":2.358333181,"collection_recovery_fee":0.969633296,"collection_12_months_medical":0,"application_type":"INDIVIDUAL","last_week_pay":150,"accounts_delinquent":0,"total_collection_amount":57,"total_current_balance":180824,"total_revolving_credit_limit":17254,"loan_status":1},{"id":5570198,"loan_amount":13219,"funded_amount":8421,"funded_amount_investor":11491.9273,"term":58,"batch_enrolled":"BAT2575549","interest_rate":13.70578554,"grade":"A","sub_grade":"A5","property":"MORTGAGE","emp_duration":59340.15632,"verification_status":"Source Verified","payment_plan":"n","loan_title":"debt_consolidation","debt_to_income":25.45371024,"delinquency_-_two_years":0,"inquires_-_six_months":0,"open_account":14,"public_record":0,"revolving_balance":424,"revolving_utilities":46.33362428,"total_accounts":34,"initial_list_status":"f","total_received_interest":886.6513075,"total_received_late_fee":0.012856746,"recoveries":7.251446327,"collection_recovery_fee":0.659579988,"collection_12_months_medical":0,"application_type":"INDIVIDUAL","last_week_pay":11,"accounts_delinquent":0,"total_collection_amount":32,"total_current_balance":93111,"total_revolving_credit_limit":15420,"loan_status":1},{"id":2418688,"loan_amount":9445,"funded_amount":10405,"funded_amount_investor":13680.94025,"term":59,"batch_enrolled":"BAT1104812","interest_rate":15.05986162,"grade":"B","sub_grade":"D5","property":"RENT","emp_duration":57120.30762,"verification_status":"Verified","payment_plan":"n","loan_title":"debt_consolidation","debt_to_income":23.28512795,"delinquency_-_two_years":0,"inquires_-_six_months":1,"open_account":20,"public_record":0,"revolving_balance":2313,"revolving_utilities":35.27762392,"total_accounts":18,"initial_list_status":"w","total_received_interest":8904.411534,"total_received_late_fee":0.059270779,"recoveries":6.87638678,"collection_recovery_fee":0.7256838,"collection_12_months_medical":0,"application_type":"INDIVIDUAL","last_week_pay":31,"accounts_delinquent":0,"total_collection_amount":295,"total_current_balance":148691,"total_revolving_credit_limit":6239,"loan_status":1}]
    
  ]
```
![postman sample image](https://github.com/ada-nai/loan-default/blob/master/snapshots/local_predict.png)

5. Hit Send! If everything worked fine, you should get a response with `status:200`
```
{
    "prediction": {
        "2418688": "Non-default:0.21638743579387665",
        "2988889": "Non-default:0.19237367808818817",
        "4812352": "Non-default:0.20028133690357208",
        "5570198": "Non-default:0.22031459212303162",
        "6520170": "Non-default:0.287741482257843",
        "21977194": "Non-default:0.18510283529758453",
        "32010352": "Non-default:0.238918274641037",
        "35650974": "Default::0.5199999809265137",
        "59836347": "Default::0.4399999976158142",
        "62500766": "Non-default:0.19213347136974335"
    }
}
```
![postman response]()

***



# Containerizing code
* The objective is to perform serverless deployment of the script via [AWS Lambda](https://aws.amazon.com/lambda/)
* The code has been containerized using Docker
* The `Dockerfile` is provided in the project files with the help of which an image can be built for the implementation
* The pre-requisite for building an image is to have [Docker/Docker Desktop](https://docs.docker.com/engine/install/) installed 
* Run the Docker daemon  

* To build the image, enter the following command from root directory (where the Dockerfile is located)
```
docker build -t loan-default .
```
* Once the image is build, run a container of the image:  
```
docker run -it --rm -p 8080:8080 loan-default
```
* Once the container is running, use the [same process](https://github.com/ada-nai/ag-mlcamp/wiki/Loan-Default-Prediction/_edit#testing-endpoint)(well, almost) as mentioned earlier for making predictions

![local_docker](https://github.com/ada-nai/loan-default/blob/master/snapshots/docker_local.png)  

**NB**: Note the change in target endpoint; this is for the base image ([AWS Lambda Python](https://gallery.ecr.aws/lambda/python) from which we build our docker image

# Deploying code to the cloud
* The code was deployed to AWS Lambda and tested successfully. Below are the implementation snapshots
1) Installing awscli  

![awscli](https://github.com/ada-nai/loan-default/blob/master/snapshots/awscli_install.png)  

2) Create a repository in AWS ECR  


![ecr](https://github.com/ada-nai/loan-default/blob/master/snapshots/ecr-repo.png)  

3) Create Lambda function 

![lambda](https://github.com/ada-nai/loan-default/blob/master/snapshots/lambda.png)  

4) Testing the Lambda function in console  

![lambda1](https://github.com/ada-nai/loan-default/blob/master/snapshots/test1.png)  

![lambda](https://github.com/ada-nai/loan-default/blob/master/snapshots/test2.png)  

5) Creating an endpoint using AWS API Gateway

![endpoint](https://github.com/ada-nai/loan-default/blob/master/snapshots/endpoint1.png)  

6) Deploying and testing the endpoint from the console

![console test](https://github.com/ada-nai/loan-default/blob/master/snapshots/endpoint_test.png)

7) Making predictions externally

![external api test](https://github.com/ada-nai/loan-default/blob/master/snapshots/postman-api.png)

**NB**: Looking forward to hear your feedback on the project! I will try documenting the project in more detail soon, and tag it here.