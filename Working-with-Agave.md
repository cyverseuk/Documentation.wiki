The core of the CyVerse UK infrastructure revolves around the Agave API (<http://agaveapi.co>). There are two levels to using this API: As an end user submitting jobs and as a developer creating apps. Most of the initial setup e.g. creating tokens etc are the same for both of these use cases. In this document, I will focus on using Agave as a developer (e.g. for app creation).

## App creation FAQ

* <a href="#general_q">General questions</a>
  * <a href="#faq1">What do I need to create an Agave app?</a>
  * <a href="#faq2">What should the app description file contain?</a>
  * <a href="#faq3">What should the wrapper script contain?</a>
  * <a href="#faq4">What does the HTCondor submit template do?</a>
  * <a href="#faq5">Where do my app assets live (deployment system)?</a>
  * <a href="#faq6">Where does my app execute (execution system)?</a>
  * <a href="#faq7">Where should I put my app files?</a> 
  * <a href="#faq8">Where is the app working directory?</a>
  * <a href="#faq9">How do I register Agave credentials?</a> 
  * <a href="#faq10">How do I start an Agave job?</a>
  * <a href="#faq11">I get an error saying "Invalid credentials".</a>
  * <a href="#faq12">I get an error saying "No permissions to publish app on system X" when trying to register an app.</a>
* [[ Running your app, HTCondor & Docker ]]
  * [[ How is my app submitted to the job system? ]]
  * [[ How do I create a Docker image for running a job? ]]
  * [[ Where do my input files go? ]]
* [[ Job management ]] 
  * [[ How are input files transfered? ]]
  * [[ How are output files transfered? ]]
  * [[ My job is stalled, what to do? ]]
  * [[ How can I track my jobs progress? ]]
  * [[ How do I use user parameters and files with my job? ]]

### <div id="general_q">General questions</div>

#### <div id="faq1">What do I need to create an Agave app?</div>

You will need an app description file (JSON), a wrapper script, a test script and a template submission file for HTCondor (optional). See the <a href="https://github.com/cyverseuk/renseq">renseq</a> app repository for examples.

####  <div id="faq2">What should the app description file contain?</div>

The app description file contains JSON describing the app. It is documented in detail <a href="http://developer.agaveapi.co/#apps">here</a>. This is an example app description file, containing the minimum fields that are needed:
```
{
  "name"          : "example",
  "label"         : "Example app",
  "version"       : "0.1.1",
  "executionType" : "CLI",
 
  "executionSystem"  : "cyverseUK-Batch2",
  "deploymentSystem" : "cyverseUK-Storage2",
  "deploymentPath"  : "yourdirectory/app",
  "templatePath"    : "wrapper.sh",
  "testPath"        : "test.sh",
  "parallelism"     : "SERIAL",
  "shortDescription" : "A simple example app",
  "longDescription"  : "A simple example app",
  "helpURI" : "http://example.com",
  "datePublished": "23rd Aug 2016",
  "author" : "John Doe",
  "tags": [ "testing", "example"],
  "ontology": [ ],
 
  "inputs" : [ {
      "id": "input1",
      "details" : {
        "label": "An example input file",
        "description": "As simple example input
      },
      "value": {
        "required" : "true",
        "default" : "agave://yourstoragesystem/yourdirectory/file",
        "visible":true
      },
      "semantics": {
        "minCardinality": 1,
    "maxCardinality": -1
      }
    }
  ],
  "parameters" : [
    {
      "id": "param1",
      "details" : {
        "label": "An example parameter" ,
        "description": "This parameter is a number value"
      },
      "value": {
        "required" : "true",
        "type": "number",
        "default": 7000000,
        "visible":"true"
      }
    },
    {
      "id": "param2",
      "details" : {
        "label": "Another example parameter",
        "description": "This parameter is a string"
      },
      "value": {
        "required" : "false",
        "type":"string",
        "visible":"true",
        "default":"somevalue"
      }
    }
  ]
}
```