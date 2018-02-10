# List of Key Google Cloud commands

## GCloud basic commands
``` 
gcloud auth list
```
gives list of all users and their auth

```
gcloud config list
```
Gives the account configuration list with which we have logged and default project and core of execution etc. 

```
gcloud config list --all
```
Good view of all possible options in configuration

```
gcloud app describe
```
Lists the app details.It provides info about codebucket, appid, appname etc

##Repository
Before you go any further, enable repositories in google cloud. First is you should go to console and enable the google cloud repository. Once done, you can go to command shell and create a repo with following command where i will have tensorflow-1202 repo created

```
gcloud source repos create tensorflow-1202
```
Once done, create a clone locally as 
```
gcloud source repos clone tensorflow-1202
```
**Note: You could be charged for creating the repository on the cloud. One way to overcome is using below.**

##Set default project and zone
```
gcloud config set core/project tensorflow-1202
```
gcloud config set compute/zone south-asia1-b
```


## Datalab
Datalab is a basic interactive interface which you can use to visualize and review data and build ML models over Google cloud.
It is built on Jupyter (Yes, the pythong Notebook for many Python fans!). It can be used to run Bigtable queries and many other commands for core ML engine.

```
gcloud components install datalab
```
Above components install command will update datalab instance components with latest version of packages.
```
datalab create --no-create-repository tensorflow-120
```
The above command will create a instance of datalab without repository as repo will cost you. If you want to ignore this, then go ahead and create repository as follows.

```
datalab create tensorflow-120
or
datalab create tensorflow-120 --zone asia-south-1a
```
Above command will create a instance called tensorflow-120. Now you can from this shell run http://localhost:8081 to see the Jupyter lab session. It will prompt to ask for zone and you can select one or add another command as given above.

Refer to https://cloud.google.com/compute/docs/instances/adding-removing-ssh-keys for all ssh-keys which it will prompt for creation.


