## Scratch notes on setting up automated testing with webhooks and AWS Codebuild.

#### first, push containers to AWS Elastic Cloud Repository (ECR) to provide testing context (see https://github.com/project-asgard/containers).

* create access token/secret from AWS IAM and run `aws configure` to input these credentials.

* authenticate docker client to ECR, e.g.:

`aws ecr get-login-password --region us-east-2 | docker login --username AWS --password-stdin 598751968580.dkr.ecr.us-east-2.amazonaws.com`

* define Dockerfile and build each docker container

note: I had to update docker to enable swap to build successfully
 
also: asgard-containers is my repo name

from directory containing Dockerfile: `docker build -t [image_name] .`

* tag image

`docker tag [image_name]:latest 598751968580.dkr.ecr.us-east-2.amazonaws.com/asgard-containers:[image_name]`

* push to ecr

`docker push 598751968580.dkr.ecr.us-east-2.amazonaws.com/asgard-containers:[image_name]`


#### next, get access token from github

* navigate to https://github.com/settings/tokens

* click developer settings on left sidebar

* click personal access tokens on left sidebar

* create new personal access token with repo and repo hook scopes enabled


#### finally, create build projects in codebuild

note: started from example at: https://docs.aws.amazon.com/codebuild/latest/userguide/sample-ecr.html

* create build project:

under source: Github, select repo in my github account radio. ensure report build status radio also selected.

under primary source webhook, select rebuild on change radio.

for our project, used PULL_REQUEST_CREATED or _CHANGED event types.

under start a build under conditions, add github user ids (not usernames, see https://api.github.com/users/[your_user_name]). this will prevent randos from opening PRs/running builds that run up bills.

under environment, select custom image, and choose the ECR repo/Docker image you want to build. under additional config, select needed hardware.

under buildspec, choose insert build commands, and enter the commands you need to run, e.g.:

```
version: 0.2
run-as: mpiuser

phases:
  #install:
    #If you use the Ubuntu standard image 2.0 or later, you must specify runtime-versions.
    #If you specify runtime-versions and use an image other than Ubuntu standard image 2.0, the build fails.
    #runtime-versions:
      # name: version
      # name: version
    #commands:
      # - command
      # - command
  #pre_build:
    #commands:
      # - command
      # - command
  build:
    run-as: mpiuser
    commands:
      - mkdir build && cd build
      - cmake ../ -DCMAKE_CXX_COMPILER=g++ -DASGARD_USE_MPI=1
      - make -j 8
      - ctest
      # - command
      # - command
  #post_build:
    #commands:
      # - command
      # - command
#reports:
  #report-name-or-arn:
    #files:
      # - location
      # - location
    #base-directory: location
    #discard-paths: yes
    #file-format: JunitXml | CucumberJson
#artifacts:
  #files:
    # - location
    # - location
  #name: $(date +%Y-%m-%d)
  #discard-paths: yes
  #base-directory: location
#cache:
  #paths:
    # - paths
```

run the build to establish webhook in Github. a webhook for the build should appear in https://github.com/[project]/[repo]/settings/hooks. you can click on webhooks to view the payload/response for triggering events, helpful for debugging. clicking edit will allow you to change triggering events - at least pull request and push should be enabled.

finally, update branch protection rules at https://github.com/[project]/[repo]/settings/hooks and click the checkboxes for any builds you want to require before merge.




