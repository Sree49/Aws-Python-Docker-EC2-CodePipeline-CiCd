AWS Python project using CodePipeline CI/CD


AWS CodeBuild:

Create new Project add github as source and provide url. select environment as Managed image- ubuntu. select iam role (new role or existing). Use buildspec.yml file. 

Create 2 parameters in AWS Systems Manager to store docker username and password.

Grant IAM role SSMFullaccess or required access to get parameters

AWS Code Pipeline:

Create new Pipeline, select IAM role, source provider: github, next add build stage- select CodeBuild project. Skip deploy and create pipeline and verify.
