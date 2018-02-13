# Agent - Developer Guide

This file includes all the information you need to know about RHOCI agents.


* What type of agents there are?

```
There is only one type - Jenkins. You can find it in [rhoci/agent/jenkins_agent.py](https://github.com/bregman-arie/rhoci/tree/master/rhoci/agent)
If you are adding a new agent, know there is a class you should inherit from in [rhoci/agent/agent.py](https://github.com/bregman-arie/rhoci/blob/master/rhoci/agent/agent.py)
```

* Is the agent responsible for pulling all the information?

```
Yes and no.
When you'll first start RHOCI, the agent will pull the information regarding: all jobs (last build status), all plugins and all nodes.
From that point forward it will check for new/deleted jobs every hour but it will mostly rely on Jenkins pushing data than pulling.
```
