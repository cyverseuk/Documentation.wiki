* <a href="#general-questions">General questions</a>
  * <a href="#what-do-i-need-to-create-an-agave-app">What do I need to create an Agave app?</a>
  * <a href="#what-should-the-app-description-file-contain">What should the app description file contain?</a>
  * <a href="#what-should-the-wrapper-script-contain">What should the wrapper script contain?</a>
  * <a href="#what-does-the-htcondor-submit-template-do">What does the HTCondor submit template do?</a>
  * <a href="#where-do-my-app-assets-live-deployment-system">Where do my app assets live (deployment system)?</a>
  * <a href="#where-does-my-app-execute-execution-system">Where does my app execute (execution system)?</a>
  * <a href="#where-should-i-put-my-app-files">Where should I put my app files?</a> 
  * <a href="#where-is-the-app-working-directory">Where is the app working directory?</a>
  * <a href="#how-do-i-register-agave-credentials">How do I register Agave credentials?</a> 
  * <a href="#how-do-i-start-an-agave-job">How do I start an Agave job?</a>
  * <a href="#i-get-an-error-saying-invalid-credentials">I get an error saying "Invalid credentials".</a>
  * <a href="#i-get-an-error-saying-no-permissions-to-publish-app-on-system-x-when-trying-to-register-an-app">I get an error saying "No permissions to publish app on system X" when trying to register an app.</a>
* <a href="#running-your-app-htcondor--docker">Running your app, HTCondor & Docker</a>
  * <a href="#how-is-my-app-submitted-to-the-job-system">How is my app submitted to the job system?</a>
  * <a href="#how-do-i-create-a-docker-image-for-running-a-job">How do I create a Docker image for running a job?</a>
  * <a href="#automated-builds-from-github">How Do I connect my app on Github with Docker (automated builds from github)?</a>
  * <a href="#How-do-I-version-my-Docker-file-using-git">How do I version my Docker file using git?"</a>
  * <a href="#where-do-my-input-files-go">Where do my input files go?</a>
* <a href="#job-management">Job management</a> 
  * <a href="#how-are-input-files-transferred">How are input files transferred?</a>
  * <a href="#how-are-output-files-transferred">How are output files transferred?</a>
  * <a href="#my-job-is-stalled-what-to-do">My job is stalled, what to do?</a>
  * <a href="#how-can-i-track-my-job-progress">How can I track my jobs progress?</a>
  * <a href="#how-do-i-use-user-parameters-and-files-with-my-job">How do I use user parameters and files with my job?</a>
  * <a href="#can-i-create-a-personal-folder-in-the-cyverse-uk-storage-system">Can I create a personal folder in the CyVerse UK Storage system?</a>

**************************

### [General questions](#general-questions)

#### [What do I need to create an Agave app?](#what-do-i-need-to-create-an-agave-app)

You will need an app description file (JSON), a wrapper script, a test script and a template submission file for HTCondor (optional). See the <a href="https://github.com/cyverseuk/renseq">renseq</a> app repository for examples.

####  [What should the app description file contain?](#what-should-the-app-description-file-contain)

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

#### [What should the wrapper script contain?](#what-should-the-wrapper-script-contain)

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

#### [What does the HTCondor submit template do?](#what-does-the-htcondor-submit-template-do)

The submit template contains the 'front matter' for a condor submission file, as documented here. After the arguments and inputs lines are added, it can be submitted to the condor cluster using the `condor_submit` command.There are by now many CyVerseUK submit template examples which you can get inspired from. However, if you are not sure about any syntax, this is a good website to go to: href="http://research.cs.wisc.edu/htcondor/manual/current/condor_submit.html">condor_submit manual</a>  .


#### Where do my app assets live (deployment system)?

The files related to your app (wrapper, submit template, any other files you need to execute) are stored on the **deployment system**. For CyVerse UK at EI, this is named 'cyverseUK-storage2'. This is known in the VM environment as 'condor-master' and it is also where our main Isilon storage is mounted. See other apps on that system for the directory structure, which is in flux at the time of writing.

#### Where does my app execute (execution system)?

The execution of your app consists of the copying of all input files from wherever they may be to a working directory on the **execution system**. After that the wrapper script will be processed by Agave and executed. **This is all handled by Agave**. This means that you have no influence over where files go or what their path will be, this will be filled in by Agave in your wrapper.sh when setup correctly.

#### Where should I put my app files?

Your app assets need to be stored on the deployment system. They will be copied to the execution system whenever a job is run, together with the user inputs.

#### Where is the app working directory?

The app working directory is created on the execution system. The absolute location may vary, so you should not use absolute paths anywhere.

#### How do I register Agave credentials?

You will need to register for a (free) CyVerse account first <a href="https://user.cyverse.org/">here</a>. Then, setup Agave credentials by following the following steps. It might help to download and install the <a href="https://github.com/cyverse/cyverse-sdk">agave command line tool</a> on your PATH to allow you to run agave commands easier. We will assume you have the tools installed in the following guide:  
<details>
 <summary>Expand source</summary>
 <p>
 ``` 
user@server:~$ tenants-init
Please select a tenant from the following list:
[0] agave.prod
[1] araport.org
[2] designsafe
[3] iplantc.org
[4] irec
[5] irmacs
[6] sgci
[7] tacc.prod
[8] vdjserver.org
Your choice [3]: 3
user@server:~$ clients-create -N cli_client -u username -S
API password: *enter your CyVerse password*
Successfully created client cli_client
key: *somekeytoken*
secret: *somesecrettoken*
user@server:~$ auth-tokens-create -S
API password:
Token for iplantc.org:username successfully refreshed and cached for 14400 seconds
*sometoken*
user@server:~$
```
</p></details>

#### How do I start an Agave job?

After you've created credentials and install the agave command line tools, run `jobs-submit -F runexample.json` to submit a new job. An example job submission file is shown here:  
<details>
 <summary>Expand source</summary>
 <p>
 ```
{
  "name" : "example",
  "appId": "example-0.1.1",
  "archive": "true",
  "batchQueue": "normal",
  "inputs": {
    "input1" : "http://github.com/youruser/yourrepo/file.txt",
  },
  "parameters": {
    "param1" : 2
    "param2" : "something interesting"
  }
}
```
</p></details>

#### I get an error saying "Invalid credentials".

After you've registered your credentials, your token will expire after 4 hours. You can run `auth-tokens-refresh -S` to refresh it.

#### I get an error saying "No permissions to publish app on system X" when trying to register an app.

#### What is the difference between a tenant and a system? and why do I need to specify a tenant?

A tenant is which Agave API you want to use (there is more than one copy running in the world). A system is which hardware within the tenant you want to use.

*****************

### Running your app, HTCondor & Docker

#### How is my app submitted to the job system?

The app is submitted to the HTCondor cluster through the wrapper script. This means your wrapper script must call condor_submit at some point with a valid submission file, otherwise it will run on the submission node which will congest the cluster.

#### How do I create a Docker image for running a job?

Current practice is to publish a Dockerfile (described <a href="https://docs.docker.com/engine/reference/builder/">here</a> and in [[ Docker ]]) in a GitHub repository, preferably a specific repository for your single app. This will allow you to create an Automated Build on the <a href="https://hub.docker.com/">Docker hub</a>, which builds a Docker image from your Dockerfile. If you then specify the name of your docker image in your HTCondor submission template, HTCondor will pull the image automatically. 

_**Remember to version your images! Pulling the `:latest` tag will not always get the most up to date image!**_

#### [How do I connect my app on Github with Docker ( automated builds from github)](#automated-builds-from-github)?

When you push changes of your App onto Github, Docker can automatically adapt those changes. This is called an automatic build. How to configure automated builds is described href="https://docs.docker.com/docker-hub/github/">here</a>.

#### How do I version my Docker file using git?
You can version your Docker-build using git. But you need to manually change the name of your Docker container in the specific HTCcondor submission file. In your local git repo do:
<details> <p>
git tag -a v0.0.X -m "version X" 
git push origin v0.0.X
 </p></details>

(You can push all the tags with --tags). Note that you need to specify origin master, as otherwise the tagging does not work. Then, manually add the tag to the HTCcondor submission file. Your version name will appear in the Tag column in the build details on the specific docker automated build.

#### How do I publish my Docker with the CyVerseUK docker hub?
Please ask someone from the CyVerseUK team to invite you to the CyVerseUK Organisation and provide them with the email address you have used for your docker account. Please move your automated builds there when it's ready for documentation purposes.

#### Where do my input files go?

Input files are submitted through Agave. If they are stored in an Agave system, you can refer to them using an agave link e.g. : "agave://some-storage-system/home/yourdir/file.txt". They can also be in a web accessible location e.g.: "http://github.com/you/repo/file.txt". These files will then be copied by agave into the execution working directory.

**************

### Job Management

#### How are input files transferred?

Once the inputs are copied into place by Agave, they are distributed to the relevant compute node by HTCondor. When running a job using Docker, it will copy your files into a volume in the docker container and make them accessible. It is important to explicitly list all the input files you expect to be transferred in the `transfer_inputs` line in the submission file.

#### How are output files transferred?

HTCondor monitors your jobs working directory for changes, and will transfer any files that have been newly created since the job start. If you want to explicitly list the outputs that you want transferred back, use the `transfer_output_files` directive, documented in more detail <a href="https://research.cs.wisc.edu/htcondor/manual/v7.6/2_5Submitting_Job.html#SECTION00354300000000000000">here</a>.

#### How do I use user parameters and files with my job?

User parameters and inputs are transferred into your jobs working directory. Their name, locations and values will be substituted in your wrapper.sh and are thus present in your execution script. They can be fed to the HTCondor submission file using the 'arguments' and `transfer_input_files` directives after which HTCondor will manage their transfer.
