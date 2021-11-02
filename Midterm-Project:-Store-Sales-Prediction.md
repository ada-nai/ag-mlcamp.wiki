# Problem Description 
The sales in the mega marts are critical to make them sustainable. As a matter of fact, the rise of several marts have created buyers of different categories which are critical about quality of product at the right price. 

The objective of the [problem](https://machinehack.com/hackathons/data_analytics_championship/overview) is to build an ML model and predict the sales of each product from each outlet. 

The solution is devised in a manner that for a given item in a particular store, the sales for that item in the said store would be predicted; based on which inventories can be managed.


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

* Analysis of the data can be viewed in the notebook attached: [Store sales]()


***

# Directory Structure

The directory structure of the project should include below files useful for the project implementation:

> . sales   
> ├── Dockerfile    
> ├── Pipfile   
> ├── Pipfile.lock   
> ├── store_sales.ipynb  
> ├── dv.bin  
> ├── model.bin      
> ├── test_sample.json   
> ├── train.csv  
> ├── predict.py  
> └── train.py     

**Note**: There could be other files too, they can be ignored

# Model Training
* The data was pre-processed using different techniques 
* Different models were used to train the data and evaluate performance 
* Hyperparameter tuning was also performed to yield better results

***

# Exporting notebook to script
*  The training of the model is converted to a script to train the model for further use
*  Objects/utilities that are required further for inference are exported/output from this script. These include:
1. `model.bin`: Includes the model object on which train data is fit
2. `dv.bin`: Includes the `DictVectorizer` object for OneHotEncoding categorical variables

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
* The Dockerfile is provided in the project files with the help of which an image can be built for the implementation
* The pre-requisite for building an image is to have [Docker](https://docs.docker.com/engine/install/) installed 

# Deploying code to the cloud
* The code can be deployed to the cloud with [Heroku](https://www.heroku.com/)