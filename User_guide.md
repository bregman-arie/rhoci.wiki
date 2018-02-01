# User Guide

* [Requirements](#requirements)
* [Installation](#installation)
* [Getting Started](#getting-started)
* [Configuration](#configuration)
* [API](#api)

## Requirements

* Python >= 2.7

## Installation

    sudo yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
    sudo yum install -y httpd python-pip python-virtualenv gcc
    virtualenv .venv && source .venv/bin/activate
    pip install .

Note that you can instead run the following two scripts

    chmod +x scripts/initial_setup.sh && scripts/initial_setup.sh
    chmod +x scripts/quick_run.sh && scripts/quick_run.sh

## Run RHOCI

    rhoci-server

## Configuration 

RHOCI loads configuration in this order:

    Default config.py - built-in. Part of RHOCI code base.
    Environment varliabes - any of the environment vairables specified in the table below that the user export (e.g. `export RHOCI_SERVER_PORT=80`)
    Configurtion file - the default configuration file (/etc/rhoci/server.conf) or the file you mentioned with parser/environment variable.
    Parser - arguments you pass with rhoci command-line invocation.

| Name | Description | Required | Default |
| ---- | ----------- | -------- | ------- |
| `RHOCI_JENKINS_URL` | Jenkins URL | Yes | -
| `RHOCI_JENKINS_USER` | Jenkins username | Yes | -
| `RHOCI_JENKINS_PASSWORD` | Jenkins username | Yes | -
| `RHOCI_CONFIG_FILE` | The configuration file from where to load additional configuration | No | /etc/rhoci/server.conf
| `RHOCI_DEBUG` | Turn on DEBUG | No | False
| `RHOCI_SERVER_PORT` | The port to use when running RHOCI server | No | 5000
| `RHOCI_UPDATE_INTERVAL` | The interval in seconds for to pull update from Jenkins | No | 3600 (Seconds)

A sample can be found in samples/server.conf
