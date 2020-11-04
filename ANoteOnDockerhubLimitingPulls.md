# A Note on Dockerhub limiting container pull rates

## Background

Merantis has acqured Docker, the company, and now they want to start making money from the docker company resources.

This means that things that used to be entirely free, will be limited, so paying customers can get premium service, beyond just support.

Lots of links below on details, reactions from different communities, etc.

This is where the IoTHarborAnywhere project can become really valuable - or at least tools to manage the frameworks created under this project umbrella.

## functionality/tool/tools management to either implement or leverage  

* Download/maintain external containers
   * dockerhub/cloud provider/OS provider/collaborator/3rd party
   * need web or other net framework set up to download and maintain within limits, or with license(s)
   * beach-head management (to insure continuous integrity/continuous monitoring viability)
* Package container repos  - similar to packnmove - 
* Move/transport/send repo
* Set up repo on far side (unpack)
* Localize 
   * set up registry
   * cookiecutter set up any local configuration for repo or registry
   * additional cookiecutter configurations per wrapper service as necessary
* Add launch script to load containers (needed ones) from the repo into registry


# References:

## Directly from docker

https://www.docker.com/pricing/resource-consumption-updates

https://www.docker.com/blog/what-you-need-to-know-about-upcoming-docker-hub-rate-limiting/

https://www.docker.com/blog/checking-your-current-docker-pull-rate-limits-and-status/

## Harbor reaction

https://goharbor.io/docs/2.1.0/administration/configure-proxy-cache/

## Cloud provider reactions

https://www.openshift.com/blog/mitigate-impact-of-docker-hub-pull-request-limits

https://cloud.google.com/blog/products/containers-kubernetes/mitigating-the-impact-of-new-docker-hub-pull-request-limits

https://aws.amazon.com/blogs/containers/advice-for-customers-dealing-with-docker-hub-rate-limits-and-a-coming-soon-announcement/

## CI/CD reactions

https://support.circleci.com/hc/en-us/articles/360050623311-Docker-Hub-rate-limiting-FAQ

https://about.gitlab.com/blog/2020/10/30/mitigating-the-impact-of-docker-hub-pull-requests-limits/

https://github.com/kedacore/keda/issues/995

https://community.atlassian.com/t5/Bitbucket-Pipelines-questions/Docker-Hub-Pull-limitation-announcement-impact/qaq-p/1520896

## Reaction in tech news

https://www.theregister.com/2020/10/28/docker_pull_rate_limit_1_november/

## Blog reactions

https://dzone.com/articles/dockerhub-news-and-the-impact-for-us-developers

https://poweruser.blog/avoiding-the-docker-hub-retention-limit-e18cdcacdfde

https://medium.com/rockedscience/fixing-docker-hub-rate-limiting-errors-in-ci-cd-pipelines-ea3c80017acb

https://www.reddit.com/r/docker/comments/delwc0/restricting_users_from_pulling_from_docker_hub/


