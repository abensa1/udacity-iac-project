# CD12352 - Infrastructure as Code Project Solution
# Aljaz Bensa

## Infrastructure Diagram
<img src="../images/Udacity_IAC_Project.jpeg" alt="Infrastrucure Diagram">

## Spin up instructions
The Udagram solution is split into two config files (network & udagram) which need to be executed in the following order:

1. `./iacrun.sh deploy udacity-iac-project network.yml network-parameters.json`

2. `./iacrun.sh deploy udacity-iac-project-udagram udagram.yml udagram-parameters.json`

You need to make sure the network config is executed successfully prior to executing udagram config.


## Tear down instructions
To teardown the solution, execute the following scripts:
1. `./iacrun.sh delete udacity-iac-project-udagram`
2. `./iacrun.sh delete udacity-iac-project`

## Other considerations
The default AWS region is curently set as **eu-west-2**, if you'd like to deploy to a different region, open the iacrun.sh file and chnage the **REGION** varibale on line 24 to the desired region.

## Solutiuon Evidence

- Network Events
<img src="../images/Network_events.png">

- Network Outputs
<img src="../images/Network_Outputs.png">

- S3 bucket
<img src="../images/S3_Bucket.png">

- Udagram Events-1
<img src="../images/Udagram_Events_pt1.png">

- Udagram Events-2
<img src="../images/Udagram_Events_pt2.png">

- Udagram Events-3
<img src="../images/Udagram_Events_pt3.png">

- Udagram Website URL
<img src="../images/Udagram_Outputs.png">

- Website
<img src="../images/website.png">