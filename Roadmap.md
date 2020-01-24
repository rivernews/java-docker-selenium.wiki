# Qualitative Data Research Project

1. Scrapping data
1. Data storing (archiving)
1. Data pipeline: from scaling up scraper to cloud automation
1. NLP analysis

## Goal: test out Scraper in Java

- [x] Setup [docker container](https://github.com/SeleniumHQ/docker-selenium) environment based on selenium. Know how to watch the UI.
- [x] Create & run Java program in container environment same as selenium...? Or two containers, one selenium, one java scraper.
- [x] [Write code to control Selenium](https://selenium.dev/documentation/en/) and test scraper and verify browser in VNC. Following [this post](https://www.pawangaria.com/post/docker/debugging-docker-container-with-realvnc/).
- [ ] Life cycle for scraper container - from java source code to execution - how to compile java code? How to run java code?
    - Our Vscode Java Container is just a development environment - the container is for compiling java and run java code, it's JDK. But when deployed, we don't need JDK, we just need JRE, the runtime toolkit.
    - So, we probably should not target this vscode devcontainer for deploying on cloud and running the scraper.
    - Indeed, we can make the executable from the devcontainer, and that should be its main purpose - dev and compile (generate) java executable, or JAR. And we can test it locally to run the scraper.
- At this point we havne't think of database or data store. But we're confident Java can handle all at the end, just need some learning time.
- [x] We can further explore selenium and interaction with glassdoor webpage.
- [x] Design scrapping flow.
- [ ] We need to start thinking about how the data pipeline and data store looks like.
- [ ] Before deployment, we need to figure out a way to build and launch via container. Also need to think about how to streamline the process. [This SO explains all](https://stackoverflow.com/questions/27767264/how-to-dockerize-maven-project-and-how-many-ways-to-accomplish-it) - from build using docker, to execute in docker using JRE-installed image.
- [ ] Deployment will be a different story - and the good news is probably the executable can be run in selenium container, since it has JRE. We might not just want executing JAR at the end, we may want a web server that can manage executing JAR, or do cronjob. Still, the minimal requirement will be generating a container w/ JAR, and use K8 cronjob to run the container. To sum up:
    - Spin up a web server, and expose an API to execute JAR, which launches the scraper
    - Pack JAR in a simple container, and create K8 cronjob running the container.

- [ ] Redefine next steps to build a scalable scraper service.