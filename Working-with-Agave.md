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
* <a href="#condor_docker_q">Running your app, HTCondor & Docker</a>
  * <a href="#faq13">How is my app submitted to the job system?</a>
  * <a href="#faq14">How do I create a Docker image for running a job?</a>
  * <a href="#faq15">Where do my input files go?</a>
* <a href="#job_q">Job management</a> 
  * <a href="#faq16">How are input files transferred?</a>
  * <a href=#faq17">How are output files transferred?</a>
  * <a href="#faq18">My job is stalled, what to do?</a>
  * <a href="#faq19">How can I track my jobs progress?</a>
  * <a href="#faq20">How do I use user parameters and files with my job?</a>
  * <a href="#faq21">Can I create a personal folder in the CyVerse UK Storage system?</a>

### <div id="general_q">General questions</div>

#### <div id="faq1">What do I need to create an Agave app?</div>

You will need an app description file (JSON), a wrapper script, a test script and a template submission file for HTCondor (optional). See the <a href="https://github.com/cyverseuk/renseq">renseq</a> app repository for examples.

####  <div id="faq2">What should the app description file contain?</div>

The app description file contains JSON describing the app. It is documented in detail <a href="http://developer.agaveapi.co/#apps">here</a>. This is an example app description file, containing the minimum fields that are needed:  
<details>
  <summary>Expand source</summary>
  <p>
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
</p></details>

#### <div id="faq3"> What should the wrapper script contain?</div>

The wrapper script is executed on your execution system by Agave after expansion of the variables in it. See <a href="http://developer.agaveapi.co/#wrapper-templates">here</a> for details. This is an example wrapper script for the app described above:  
<details>
 <summary>Expand source</summary>
  <p>
  ```
#!/bin/bash
 
# create the submission file from the template
cp lib/templatesubmit.htc lib/condorsubmit.htc
  
# create the arguments entry using our parameters (the ids are the same as given in the app description JSON)
echo arguments = ${param1} ${param2} >> lib/condorsubmit.htc
 
# create the input_files entry using out inputs
echo transfer_input_files = ${input1} >> lib/condorsubmit.htc
  
# add the 'queue' line to submit 1 job
echo queue >> lib/condorsubmit.htc
  
# submit our job to HTCondor and store the job id
jobid=`condor_submit lib/condorsubmit.htc`
jobid=`echo $jobid | sed -e 's/Sub.*uster //'`
jobid=`echo $jobid | sed -e 's/\.//'`
 
# follow the progress of our job with condor_tail, which exits when the job is done
condor_tail -f $jobid
 
exit 0
```
</p></details>