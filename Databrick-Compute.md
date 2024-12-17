
### **Create Compute**

 Type of Compute Systems:

The main difference between all-purpose compute and job compute in Azure is that all-purpose compute is used for data analysis, while job compute is used for running automated jobs: 

* All-purpose compute: Used to analyze data in notebooks, and can be created, terminated, and restarted using the UI, CLI, or REST API
* Job compute: Used to run automated jobs
Here are some pricing models for Azure Databricks compute: 

* All-purpose compute: Standard costs $0.40 per DBU/hour, and Premium costs $0.55 per DBU/hour
* Jobs compute: Standard costs $0.15 per DBU/hour, and Premium costs $0.30 per DBU/hour
* Light jobs compute: Standard costs $0.07 per DBU/hour, and Premium costs $0.22 per DBU/hour



###  **Databrik runtime version**

Databricks Runtime versions are released on a regular basis:

1.Long Term Support versions are represented by an LTS qualifier (for example, 3.5 LTS). For each major release, we declare a “canonical” feature version, for which we provide three full years of support. 
2. Major versions are represented by an increment to the version number that precedes the decimal point (the jump from 3.5 to 4.0, for example). They are released when there are major changes, some of which may not be backwards-compatible.




Ref:
* https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/databricks-runtime-ver
* Databricks Unit (DBU) is a unit of processing power that Databricks uses to bill users for the computational resources they use on the 
  Databricks Lakehouse Data Platform.


## DBU Details

* What it measures
* DBUs measure the amount of processing power used per hour. They encapsulate the total use of compute resources like CPU, memory, and I/O. 
* How it's billed
* Databricks bills users based on per-second usage. To calculate the total cost, multiply the number of DBUs used by the dollar rate for each 
  DBU. 

* DBU usage depends on several factors, including: 
* Instance size and type: The size and type of instance running Azure Databricks 
* Workload type: The type of workload, such as SQL, data science, or machine learning 
* Cloud provider: The cloud provider (AWS, Azure, or GCP) where the Databricks workspace is deployed 
* Cloud region: The cloud region where the Databricks workspace is located 
* Databricks Edition: The Databricks Edition, such as Standard, Premium, or Enterprise 
* The DBU model ensures that users only pay for the compute power they utilize. Databricks also offers features like auto-scaling and auto-termination to help manage compute costs




## **Community Edition**

* 
* 



## **Azure databrick**

* Configration
* Notebook
* Libraries
* Event log
* Spark UI
* Driver logs
* Metrics
* Apps

