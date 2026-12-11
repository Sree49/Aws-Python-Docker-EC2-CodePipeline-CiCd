AWS Python project using CodePipeline CI/CD


AWS CodeBuild:

Create new Project add github as source and provide url. select environment as Managed image- ubuntu. select iam role (new role or existing). Use buildspec.yml file. 

Create 2 parameters in AWS Systems Manager to store docker username and password.

Grant IAM role SSMFullaccess or required access to get parameters.

<img src="./images/parameter-store.png" alt="Parameter Store" width="400">

<img src="./images/codebuild.png" alt="Code Build" width="400">

<img src="./images/docker.png" alt="docker" width="400">

AWS Code Pipeline:

Create new Pipeline, select IAM role, source provider: github, next add build stage- select CodeBuild project. Skip deploy and create pipeline and verify.

<img src="./images/code-pipeline.png" alt="Code Pipeline" width="400">

AWS CodeDeploy:

Create new application. Choose where to deploy (ec2/lambda/ecs). select ec2. 

Create new ec2 instance (ubuntu) with tags mentioned. Need to install codepipeline agent on this machine.

follow steps mentioned in below url:

https://docs.aws.amazon.com/codedeploy/latest/userguide/codedeploy-agent-operations-install-ubuntu.html \
(replace bucket name and region) and use sudo ./install auto

create role- use case select codedeploy , click next and create role. also provide ec2 fullaccess. (so that codedeploy can also talk to ec2- you can create another role for this or combine in same role).

attach this role to ec2. restart agent service.

In CodeDeploy- add deployment group. select service role. (if used same role select previous one or else create new role and provide ec2fullaccess) \
select amazon ec2 instances and provide key value tag pair. click create deployment group.

Create deployment: select deployment group, github account, repo details, commit id (for checking only contnous delivery), appspec.yaml

In CodePipeline- add new stage- Code deploy app select.









