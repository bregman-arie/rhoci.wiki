# Agent - Developer Guide

This file includes all the information you need to know about RHOCI agents.


* What type of agents there are?

```
There is only one type - Jenkins. You can find it in [rhoci/agent/jenkins_agent.py](https://github.com/bregman-arie/rhoci/tree/master/rhoci/agent)
If you are adding a new agent, know there is a class you should inherit from in [rhoci/agent/agent.py](https://github.com/bregman-arie/rhoci/blob/master/rhoci/agent/agent.py)
```

* Where agent is 

```
In rhoci/models.py. It holds all the DB models.
```
