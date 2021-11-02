# Problem Description 
The sales in the mega marts are critical to make them sustainable. As a matter of fact, the rise of several marts have created buyers of different categories which are critical about quality of product at the right price. 

The objective of the [problem](https://machinehack.com/hackathons/data_analytics_championship/overview) is to build an ML model and predict the sales of each product from each outlet. We also need to use the model to analyse the properties of the product in the stores and find ways to increase sales. 


***



# Data and Analysis

* The data provided comprises of train and test sets
* There are 8 input features and one numerical/continuous target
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




# Model Training
* The data was pre-processed using different techniques 
* Different models were used to train the data and evaluate performance 
* Hyperparameter tuning was also performed to yield better results

***

# Exporting notebook to script
*  The training of the model is modularized by creating a script to train the model for further use
*  Objects that are required further for inference are exported/output from this script. These include:

***


# Creating endpoint
* Once the utilities are ready to be used for inference in the `predict` script
* Once the web server is functioning, it can be used to serve requests posted to the endpoint
* To run the script using Flask, run: 
```
python predict.py
```



***

# Depedency management 
* The dependencies are managed using `pipenv`


***


# Containerizing code
* The code has been containerized using Docker

# Deploying code to the cloud
* The code can be deployed to the cloud with Heroku