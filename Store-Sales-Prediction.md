# Problem Description 
The sales in the mega marts are critical to make them sustainable. As a matter of fact, the rise of several marts have created buyers of different categories which are critical about quality of product at the right price. 

The objective of the [problem](https://machinehack.com/hackathons/data_analytics_championship/overview) is to build an ML model and predict the sales of each product from each outlet. 

The solution is devised in a manner that for a given item in a particular store, the sales for that item in the said store would be predicted; based on which inventories can be managed.  

[Project repo](https://github.com/ada-nai/ag-mlcamp/tree/master/7-midterm-project) for reference

***



# Data and Analysis

* The data provided comprises of train and test sets
* There are 8 input features and one numerical/continuous target (sales)
* The data attribute description is mentioned below: 

Data attributes: 

    Item_ID: Item Identification Number
    Item_W: Item Weight
    Item_Type: Item
    Item_MRP: MRP of the Product
    Outlet_ID: Outlet ID
    Outlet_Year: Outlet Establishment year
    Outlet_Size: Size of the outlet
    Outlet_Type: Type of the outlet
    Sales: Total sales from the outlet

    Train: 87864 rows x 09 columns

    Test: 37656 rows x 09 columns

* Analysis of the data can be viewed in the notebook attached: [store_sales.ipynb](https://github.com/ada-nai/ag-mlcamp/blob/master/7-midterm-project/store_sales.ipynb)

## Viewing Notebook
* The notebook can be run on a cloud platform
1. Colab: [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ada-nai/ag-mlcamp/blob/master/midterm-project/store_sales.ipynb)
2. Binder: [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/ada-nai/ag-mlcamp/HEAD?labpath=%2Fmidterm-project%2Fstore_sales.ipynb)
* To run the notebook on your local machine, you need to install [Jupyter](https://jupyter.org/install) in your environment. It can be installed using pipenv (see demonstration below), however the dockerfile could get bulky, thus increasing size of the image


***


# Setting up locally
* Ensure you have [git](https://git-scm.com/downloads) installed and configured
* In your machine, create a directory:  
```
mkdir store-sales
```
```
cd store-sales  
```

* Clone the repository
```
git clone https://github.com/ada-nai/ag-mlcamp.git
```

## Directory Structure

The directory structure of the project should include below files useful for the project implementation:

### File structure of repository:  

store-sales  
└── ag-mlcamp  
&nbsp;&nbsp;&nbsp;&nbsp;           ├── chapter-3  
&nbsp;&nbsp;&nbsp;&nbsp;           ├── chapter-4  
&nbsp;&nbsp;&nbsp;&nbsp;           ├── chapter-5  
&nbsp;&nbsp;&nbsp;&nbsp;           ├── chapter-5-hw  
&nbsp;&nbsp;&nbsp;&nbsp;           ├── chapter-6    
&nbsp;&nbsp;&nbsp;&nbsp;           └── **_midterm-project_**  </pre>  

* Navigate to `midterm_project`:  
```
cd ag-mlcamp/midterm-project/
```

### File structure of `midterm-project`:  
> . midterm-project  
> &nbsp;&nbsp;&nbsp;&nbsp; ├── Dockerfile    
> &nbsp;&nbsp;&nbsp;&nbsp; ├── Pipfile   
> &nbsp;&nbsp;&nbsp;&nbsp; ├── Pipfile.lock   
> &nbsp;&nbsp;&nbsp;&nbsp; ├── store_sales.ipynb  
> &nbsp;&nbsp;&nbsp;&nbsp; ├── dv.bin  
> &nbsp;&nbsp;&nbsp;&nbsp; ├── model.bin      
> &nbsp;&nbsp;&nbsp;&nbsp; ├── test_sample.json   
> &nbsp;&nbsp;&nbsp;&nbsp; ├── train.csv  
> &nbsp;&nbsp;&nbsp;&nbsp; ├── predict.py  
> &nbsp;&nbsp;&nbsp;&nbsp; └── train.py     

**Note**: There could be other files too, they can be ignored


***


# Model Training
* The data was pre-processed using different techniques 
* Different models were used to train the data and evaluate performance 
   * [Linear Regression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html?highlight=linear%20regression#sklearn.linear_model.LinearRegression)
   * [Decision Tree](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeRegressor.html?highlight=decisiontreeregressor#sklearn.tree.DecisionTreeRegressor)
   * [Random Forests](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestRegressor.html?highlight=randomforestregressor#sklearn.ensemble.RandomForestRegressor)
* Hyperparameter tuning was also performed to yield better results, using [RandomizedSearchCV](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.RandomizedSearchCV.html)
* Kindly view the [notebook](https://github.com/ada-nai/ag-mlcamp/wiki/Store-Sales-Prediction#viewing-notebook) for more details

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
cd sales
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
* To serve the application using `Flask` and `Gunicorn`:  
```
gunicorn --bind 0.0.0.0:5501 predict:app
```
**Note**: `5501` is the port number configured in `predict.py`. Ensure the port numbers in the `predict.py` file and gunicorn bind command are the same 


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
http://0.0.0.0:5501/predict
```
3. Body tab:    
* Body: `raw`  
* Content-Type (from the dropdown): `JSON`  
4. Body content:  
* The `test_sample.json` file has a few samples that could be pasted to the body field
* The below sample JSON object can also be used as body to make predictions
```
[
    {"item_id": "FDX31",
  "item_w": 14.83449538,
  "item_type": "Household",
  "item_mrp": 157.9916094,
  "outlet_id": "OUT018",
  "outlet_year": 2009,
  "outlet_size": "Medium",
  "outlet_location_type": "Tier 3",
  "sales": 880.525364},
   {"item_id": "FDT07",
    "item_w": 20.35357759,
    "item_type": "Snack Foods",
    "item_mrp": 188.2468412,
    "outlet_id": "OUT049",
    "outlet_year": 2009,
    "outlet_size": "Medium",
    "outlet_location_type": "Tier 3",
    "sales": 3144.629668},
    {"item_id": "FDL13",
    "item_w": 20.68202943,
    "item_type": "Canned",
    "item_mrp": 207.5607063,
    "outlet_id": "OUT046",
    "outlet_year": 2004,
    "outlet_size": "Small",
    "outlet_location_type": "Tier 3",
    "sales": 646.9358065}
    
  ]
```
![postman sample image](https://i.imgur.com/OkM2ek9.png)

5. Hit Send! If everything worked fine, you should get a response with `status:200`
```
{
    "sales": {
        "FDL13": 2006.83,
        "FDT07": 1904.66,
        "FDX31": 1725.04
    }
}
```
![postman response](https://i.imgur.com/fueaGjr.png)

***



# Containerizing code
* The code has been containerized using Docker
* The `Dockerfile` is provided in the project files with the help of which an image can be built for the implementation
* The pre-requisite for building an image is to have [Docker/Docker Desktop](https://docs.docker.com/engine/install/) installed 
* Run the Docker daemon  

**Note**: If image is to be deployed to localhost, add the bind parameter to the last line of the Dockerfile. Modify as mentioned below:  

```
ENTRYPOINT [ "gunicorn", "--bind=0.0.0.0:5501", "predict:app"]
```
* To build the image, enter the following command from root directory (where the Dockerfile is located)
```
docker build -t sales .
```
* Once the image is build, run a container of the image:  
```
docker run -it --rm -p 5501:5501 sales
```
* Once the container is running, use the [same process](https://github.com/ada-nai/ag-mlcamp/wiki/Midterm-Project%3A-Store-Sales-Prediction/_edit#testing-endpoint) as mentioned earlier for making predictions

# Deploying code to the cloud
* The code can be deployed to the cloud with [Heroku](https://www.heroku.com/)
* Assuming Docker is already installed, `Heroku CLI` also needs to be installed on the machine
* The process for deploying the existing docker image is based on the excellent, elaborative [article: `how-to-use-heroku`](https://github.com/nindate/ml-zoomcamp-exercises/blob/main/how-to-use-heroku.md) compiled by fellow course-mate @nindate. Thank you Ninad!
* Finally, the [store-item-sales](c) app is deployed to Heroku
* We can now make requests to obtain sales prediction on items. Only the `Request URL` needs to be updated when sending requests via Postman:  
```
https://store-item-sales.herokuapp.com/predict
```  


**NOTE**:
* The Dockerfile `ENTRYPOINT` for gunicorn should not include the `--bind` parameter
```
# Below line to be included if deploying to Heroku
ENTRYPOINT [ "gunicorn", "predict:app"]

``` 
* The name of the app used by me is `store-item-sales`
* The link to the app would probably be broken, however you should still be able to make predictions
* Due to technical/compatibility issues in my setup, I was forced to use a rather unconventional combination for the deployment process - [`WSL2` + `Docker Desktop` + `CMD`] (I know, right!)
* I had to refer multiple issue threads to find 'fixes' for problems during deployment. Due to time constraints, I will be listing them later and addressing them accordingly
* Besides a few alternatives, the steps to be followed for Heroku deployment are more or less the exact same as mentioned in the reference article above

