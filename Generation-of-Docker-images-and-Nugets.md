This page is dedicated to instructions on how to generate docker images and nugets.

# Blackboard Docker Image on Dockerhub
To generate a new Blackboard docker image that is available on dockerhub, navigate to the following github repository [`https://github.com/D-WIS/Semantic-Server-Deploy/actions`](https://github.com/D-WIS/Semantic-Server-Deploy/actions), then click on `Deploy to Docker` (on the left hand side), next choose `Run workflow` and after about 3 to 4 minutes, a new docker image will be available on dockerhub: [`https://hub.docker.com/repository/docker/digiwells/ddhubserver/general`](https://hub.docker.com/repository/docker/digiwells/ddhubserver/general)

# Nuget Blackboard Client Reference Implementation with OPC Foundation SDK
To generate new nugets after upgrading the vocabulary, you need to edit the following scripts: [`pack-reference-implementation.bat`](https://github.com/D-WIS/DDHub-DSID-WP2-Common/blob/main/src/DWIS.Vocabulary.OPCUA/pack-reference-implementation.bat) and [`push-packages.bat`](https://github.com/D-WIS/DDHub-DSID-WP2-Common/blob/main/src/DWIS.Vocabulary.OPCUA/push-packages.bat) by changing the nuget version number. Then you need to run those two scripts.

# Microstate Interpretation Engine
## Generate the nugets for Model and ModelShared of Microstate Interpretation Engine
There is a github action ([generate-pack-push-model.yml](https://github.com/D-WIS/MicroStateEngine/blob/main/.github/workflows/generate-pack-push-model.yml)) that is run each time code is changed in the solution. This github action does the following:
* run the program JSonSD that generates the JSon schema from the classes defined in Model
* run the program JSonCS that generates plain c# classes from the generated JSon schema. The plain classes are stored in ModelShared.
* create a version number based on the current git version and iteration (adding an "alpha" to indicate that this is work in progress).
* modify accordingly the version in the project files Model and ModelShared
* generate new nuget packages
* push the generated packages on github.org



