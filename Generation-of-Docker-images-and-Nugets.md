This page is dedicated to instructions on how to generate docker images and nugets.

# Blackboard Docker Image on Dockerhub
To generate a new Blackboard docker image that is available on dockerhub, navigate to the following github repository [`https://github.com/D-WIS/Semantic-Server-Deploy/actions`](https://github.com/D-WIS/Semantic-Server-Deploy/actions), then click on `Deploy to Docker` (on the left hand side), next choose `Run workflow` and after about 3 to 4 minutes, a new docker image will be available on dockerhub: [`https://hub.docker.com/repository/docker/digiwells/ddhubserver/general`](https://hub.docker.com/repository/docker/digiwells/ddhubserver/general)

# Nuget Blackboard Client Reference Implementation with OPC Foundation SDK
To generate new nugets after upgrading the vocabulary, you need to edit the following scripts: [`pack-reference-implementation.bat`](https://github.com/D-WIS/DDHub-DSID-WP2-Common/blob/main/src/DWIS.Vocabulary.OPCUA/pack-reference-implementation.bat) and [`push-packages.bat`](https://github.com/D-WIS/DDHub-DSID-WP2-Common/blob/main/src/DWIS.Vocabulary.OPCUA/push-packages.bat) by changing the nuget version number. Then you need to run those two scripts.

# Microstate Interpretation Engine
## Generate the 