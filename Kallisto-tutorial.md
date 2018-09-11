This tutorial will show you how to run an Agave application via command line.
We'll use Kallisto with the same data as [the CyVerse Tools and Services Workshop](https://cyverse-cyverse-tools-and-services-workshop.readthedocs-hosted.com/en/latest/#).

First of all you need to have a CyVerse account (go [here](https://user.cyverse.org/) to register for one).
Then, setup agave credentials by following the next steps. We suggest to download and install the [agave command line tool](https://github.com/cyverse/cyverse-sdk) in your PATH to be able to run Agave commands easily.
From now on we'll assume you downloaded and installed cyverse-sdk.

Substitute in the commands below your username and the name of the client you want to create.

```user@server:~$ tenants-init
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

You received a token to prove your identity. If you later on get an error saying **"Invalid credentials"** this is because your token is expired. This normally happens after 4 hours.
To refresh your token simply run `auth-tokens-refresh -S`.

Running `apps-list` you'll be able to see a list of all the public Agave application you can run. Each application has an unique set of name and version so you will always be sure you are running the app you want.
To restrict your view to only the applications registered on our UK system run: `apps-list -S cyverseuk-batch2`.
The application we want to run is `Kallisto-0.43.0u3`.
If you are curious about how we created this application you can check it out [here](https://github.com/cyverseuk/kallisto).
In the JSON folder of the repository above you'll find a `RunKallistoApp.json` file. This is the bare minimum file you need to run the application.
The below example will allow you to build the index and perform the quantification in a single step.

```{
  "name" : "Kallisto-tutorial",
  "appId" : "Kallisto-0.43.0u3",
  "archive" : true,
  "inputs": {
    "fasta" :  "agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/01_input_fastq_transcriptome/ Arabidopsis_thaliana.TAIR10.36.cdna.all.fa",
    "fastq" : [ "agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761506_R1_001.fastq.gz_fp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761506_R2_001.fastq.gz_rp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761507_R1_002.fastq.gz_fp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761507_R2_002.fastq.gz_rp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761508_R1_003.fastq.gz_fp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761508_R2_003.fastq.gz_rp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761509_R1_004.fastq.gz_fp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761509_R2_004.fastq.gz_rp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761510_R1_005.fastq.gz_fp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761510_R2_005.fastq.gz_rp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761511_R1_006.fastq.gz_fp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761511_R2_006.fastq.gz_rp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761512_R1_007.fastq.gz_fp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761512_R2_007.fastq.gz_rp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761513_R1_008.fastq.gz_fp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761513_R2_008.fastq.gz_rp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761514_R1_009.fastq.gz_fp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761514_R2_009.fastq.gz_rp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761515_R1_010.fastq.gz_fp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761515_R2_010.fastq.gz_rp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761516_R1_011.fastq.gz_fp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761516_R2_011.fastq.gz_rp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/ SRR1761517_R1_012.fastq.gz_fp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761517_R2_012.fastq.gz_rp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761518_R1_013.fastq.gz_fp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761518_R2_013.fastq.gz_rp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761519_R1_014.fastq.gz_fp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761519_R2_014.fastq.gz_rp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761520_R1_015.fastq.gz_fp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761520_R2_015.fastq.gz_rp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761521_R1_016.fastq.gz_fp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761521_R2_016.fastq.gz_rp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761522_R1_017.fastq.gz_fp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761522_R2_017.fastq.gz_rp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/ SRR1761523_R1_018.fastq.gz_fp.trimmed.fastq.gz",
"agave://data.iplantcollaborative.org/shared/cyverse_training/tutorials/kallisto/00_input_fastq_trimmed/SRR1761523_R2_018.fastq.gz_rp.trimmed.fastq.gz"
 ]
  },
  "parameters" : {
    "index": true,
    "quant": true,
    "in_name": "Arabidopsis_thaliana.TAIR10.36.cdna.all.fa.index",
    "output": "pair01_wt_mock_r1",
    "alg": "quant",
    "single": true,
    "frag_len": 100,
    "sd": 10
  }
}```

The job itself shouldn't take long, but we need time to transfer the files across the Atlantic from the US data store to our system, and if our system is very busy you will be placed in the queue.