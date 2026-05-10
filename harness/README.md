PostScript: Main work done was see how argocd works with harness, the role of local harness agent/delegate and the remote SaaS
dashboard. In addition, the integration of cosign with Harness based deployment was also exercised as an upcoming technology for supply chain security.
 Using cosign install steps below can be useful as a playbook, if there is a need to use
cosign tool. 
1. 
https://app.harness.io/ng/account/BaA4aTv7SR66lhdqfm0HVg/module/cd/orgs/default/projects/default_project/cd-onboarding-wizard

minikube start

Begin ONE TIME
optional:
bash <(curl -fsSL https://raw.githubusercontent.com/harness-community/scripts/main/delegate-preflight-checks/cluster-preflight-checks.sh)
Checking for cluster.
Cluster connection successful.
Required memory is 2048 MiB
Available memory is 32051 MiB
Required cpu is 1000 m
Available cpu is 8000 m
Cluster has enough resources available for Harness delegate.
KUBER STEP 1 The CRD, harness agent for gitops,  etc. is injected!!
cd downloads
helm install gitops-agent ./gitops-agent.tgz --namespace harness-gitops --create-namespace

Click Verify

Verify is successful. I also ran the following command and looks argoCD garden is blooming with all the pods healthy, apparently!

kubectl get all  --namespace harness-gitops

Now, Harness CLI:

curl -LO https://github.com/harness/harness-cli/releases/download/v0.0.25-Preview/harness-v0.0.25-Preview-linux-arm64.tar.gz 
tar -xvf harness-v0.0.25-Preview-linux-arm64.tar.gz 
export PATH="$(pwd):$PATH" 
echo 'export PATH="'$(pwd)':$PATH"' >> ~/.bash_profile

which harness
/home/rranjan/Downloads/harness

Generate API key:

pat.BaA4aTv7SR66lhdqfm0HVg.670ae68f9d3fc80da552b3b4.fOF8V37hdhzReHDDNbZt

pat.BaA4aTv7SR66lhdqfm0HVg.670ae68f9d3fc80da552b3b4.fOF8V37hdhzReHDDNbZt

I need to put harness in the PATH (in whatever dir I am working in ):
. ./setharness.sh
KUBER STEP 2 Is it an endpoint on internet or in minikube, probably the former.
Login to Harness CLI:
harness login --api-key pat.BaA4aTv7SR66lhdqfm0HVg.670ae68f9d3fc80da552b3b4.fOF8V37hdhzReHDDNbZt --account-id BaA4aTv7SR66lhdqfm0HVg

But I get error here:
bash: /home/rranjan/Downloads/harness: cannot execute binary file: Exec format error

Troubleshoot:
file harness
harness: ELF 64-bit LSB executable, ARM aarch64, version 1 (SYSV), statically linked, Go BuildID=ONg_XsQs2hfLz3FO5v7e/FrwsF9pHeIjPDYAS6Ko1/epeC3PK8Pckan58xiDSC/CDS20kXCUjJTyYiGxg-L, with debug_info, not stripped

Let me delete this and reinstall with AMD, and see whether it works:
curl -LO https://github.com/harness/harness-cli/releases/download/v0.0.25-Preview/harness-v0.0.25-Preview-linux-amd64.tar.gz 
tar -xvf harness-v0.0.25-Preview-linux-amd64.tar.gz 
export PATH="$(pwd):$PATH" 
echo 'export PATH="'$(pwd)':$PATH"' >> ~/.bash_profile


This worked, the ARM version and the login is successful.
harness login --api-key pat.BaA4aTv7SR66lhdqfm0HVg.670ae68f9d3fc80da552b3b4.fOF8V37hdhzReHDDNbZt --account-id BaA4aTv7SR66lhdqfm0HVg
Welcome to Harness CLI!
Login successfully done. Yay!


KUBER STEP 2 Is it an endpoint on internet or in minikube, probably the former.
The next 3 steps, it puts things in minikube, but is it directly with harness agent or coming via the internet SaaS endpoint??

git clone https://github.com/harness-community/harnesscd-example-apps.git && cd harnesscd-example-apps

harness gitops-cluster --file podinfo/harness-gitops/cluster.yml apply --agent-identifier harnessagent

Trying to create or update cluster using the yaml= podinfo/harness-gitops/cluster.yml
cluster not found
Creating cluster with id:  gitopscluster
Successfully created cluster with id= gitopscluster

harness gitops-repository --file podinfo/harness-gitops/repository.yml apply --agent-identifier harnessagent

Trying to create or update repository using the yaml= podinfo/harness-gitops/repository.yml
repository not found
Creating repository with id:  gitopsrepo
Successfully created repository with id= gitopsrepo

harness gitops-application --file podinfo/harness-gitops/application.yml apply --agent-identifier harnessagent

Trying to create or update gitops-application using the yaml= podinfo/harness-gitops/application.yml
Application not found
Creating GitOps-Application with id:  gitops-application
Successfully created GitOps-Application with id= gitops-application

Clicked Verify to see the repository, cluster and the application are created.

My Note: If you peek into the application.yml, you will find that the clusteridentifier and repoidentifier are the ones created above, only the agentidentifier is mentioned as AGENT_NAME, is the value derived from --agent-identifier as "harnessagent". Also , during creationg of cluster and repository , you have to enter the agentidentifier as harnessagent.

"The pipeline was successfully created."

Now, clicked the "View your Gitops application".
The diagram in the browser shows gitops-application composed of a service and a deployment. But currently it has a red 
exclamation, pointing probably "out of sync".
After I sync, 4 more objects appear in the browser diagram of types Endpoint, EndpointSlice and ReplicaSet and pod.


One thing is bothering me a bit, why is this using internet site - are we still using the SaaS site:
https://app.harness.io/ng/account/BaA4aTv7SR66lhdqfm0HVg/module/cd/orgs/default/projects/default_project/get-started

https://app.harness.io/ng/account/BaA4aTv7SR66lhdqfm0HVg/module/cd/orgs/default/projects/default_project/gitops/applications/gitops-application?agentId=harnessagent&tab=ResourceView
In the above, the breadcrumb is:
Account: srranjan1234

Organization: default

Project: Default Project

GitOps: Applications

Can I try some of these:

https://developer.harness.io/docs/category/cd-and-gitops-tutorials    ??

Particularly, the following and the SLSA might be important:

https://developer.harness.io/docs/continuous-delivery/get-started/cd-tutorials/cosign-opa/
https://developer.harness.io/docs/software-supply-chain-assurance/slsa/overview
End ONE TIME

harness login --api-key pat.BaA4aTv7SR66lhdqfm0HVg.670ae68f9d3fc80da552b3b4.fOF8V37hdhzReHDDNbZt --account-id BaA4aTv7SR66lhdqfm0HVg

2. 
https://developer.harness.io/docs/continuous-delivery/get-started/cd-tutorials/cosign-opa/
Docker account:
srranjan/<commonOne> without embellishments srranjan@yahoo.com

docker login

BEGIN ONE TIME
docker pull srranjan/reactsvccrud:latest

docker tag srranjan/reactsvccrud:latest srranjan/reactsvccrud-dev:0.1
docker tag srranjan/reactsvccrud:latest  srranjan/reactsvccrud-staging:0.1

export IMAGE_DEV=srranjan/reactsvccrud-dev:0.1
export IMAGE_STAGING=srranjan/reactsvccrud-staging:0.1

docker push $IMAGE_DEV
docker push $IMAGE_STAGING

dev manifest digest:
sha256:75445382b6607cfa56a7c6b3af0bee672dbf072f29426ee2e44396e0871387d4

staging manifest digest
sha256:75445382b6607cfa56a7c6b3af0bee672dbf072f29426ee2e44396e0871387d4

The 2 looks exactly same, as expected.
Begin Digression for cosign build and set up
Now, cosign install looks a dangerous game, I don't know I have enough space.
git clone https://github.com/sigstore/cosign#installation

But let us try.
git clone https://github.com/sigstore/cosign
cd cosign
Before next step, I need go
sudo apt  install golang-go
which go
/usr/bin/go
echo $(go env GOPATH)
/home/rranjan/go
Next step to have cosign, probably:
go install ./cmd/cosign
There is an error, looks go version mismatch:
go: errors parsing go.mod:
/home/rranjan/harness/cosign/go.mod:3: invalid go version '1.22.8': must match format 1.23

sudo apt  remove golang-go

Now downloaded the latest one from https://go.dev/doc/install
cd Downloads

tar -C /usr/local -xzf go1.23.2.linux-amd64.tar.gz
Added export PATH=/usr/local/go/bin:$PATH to ~/.bashrc
which go
/usr/local/go/bin/go

Now, let us retry cosign build from ~/harness/cosign:
Looks build is successful.

But don't know where the cosign binary is situated.
Oh, ultimately found here: /home/rranjan/go/bin
So this corresponds to what the web page (the #installation page mentioned above) shows as $(go env GOPATH)/bin/cosign

Added the following to ~/.bashrc:
export PATH=/home/rranjan/go/bin:$PATH

After this long unwanted but necessary digression, let us remain to the main theme:


End Digression for cosign build and set up

export IMAGE_DEV=srranjan/reactsvccrud-dev:0.1
export IMAGE_STAGING=srranjan/reactsvccrud-staging:0.1

docker push $IMAGE_DEV
docker push $IMAGE_STAGING

dev manifest digest:
sha256:75445382b6607cfa56a7c6b3af0bee672dbf072f29426ee2e44396e0871387d4

staging manifest digest
sha256:75445382b6607cfa56a7c6b3af0bee672dbf072f29426ee2e44396e0871387d4



cosign sign srranjan/reactsvccrud-dev@sha256:75445382b6607cfa56a7c6b3af0bee672dbf072f29426ee2e44396e0871387d4  -a env=dev
cosign sign srranjan/reactsvccrud-staging@sha256:75445382b6607cfa56a7c6b3af0bee672dbf072f29426ee2e44396e0871387d4  -a env=staging
postScript: Looks cosign directly works on docker, but how it knows the docker hub address??

Note: These shenanigans are new to me, but looks the thing to note is that the tab 0.1 has been replaced by the digest before signing. 

I get the opportunity in the browser to use my gmail.com credential for sigstore.dev related authentication.
Let me note down the big output in console, in case I need them:
{
cosign sign srranjan/reactsvccrud-dev@sha256:75445382b6607cfa56a7c6b3af0bee672dbf072f29426ee2e44396e0871387d4  -a env=dev
Generating ephemeral keys...
Retrieving signed certificate...

	The sigstore service, hosted by sigstore a Series of LF Projects, LLC, is provided pursuant to the Hosted Project Tools Terms of Use, available at https://lfprojects.org/policies/hosted-project-tools-terms-of-use/.
	Note that if your submission includes personal data associated with this signed artifact, it will be part of an immutable record.
	This may include the email address associated with the account with which you authenticate your contractual Agreement.
	This information will be used for signing this artifact and will be stored in public transparency logs and cannot be removed later, and is subject to the Immutable Record notice at https://lfprojects.org/policies/hosted-project-tools-immutable-records/.

By typing 'y', you attest that (1) you are not submitting the personal data of any other person; and (2) you understand and agree to the statement and the Agreement terms at the URLs listed above.
Are you sure you would like to continue? [y/N] y
Your browser will now be opened to:
https://oauth2.sigstore.dev/auth/auth?access_type=online&client_id=sigstore&code_challenge=Rkb5Xy8OXlzCZGuLOj613OfEVUW4iG-NJE3EQ4FUThw&code_challenge_method=S256&nonce=2nOyDgD9UEHOuki1Lt3FKDdoyf6&redirect_uri=http%3A%2F%2Flocalhost%3A46081%2Fauth%2Fcallback&response_type=code&scope=openid+email&state=2nOyDhbJJZMjgwwZV23T1Vo1aSs
Successfully verified SCT...
tlog entry created with index: 139752728
Pushing signature to: index.docker.io/srranjan/reactsvccrud-dev

}


cosign sign srranjan/reactsvccrud-staging@sha256:75445382b6607cfa56a7c6b3af0bee672dbf072f29426ee2e44396e0871387d4  -a env=staging
As I am already authenticated to gmail due to previous command, in the browser I see only the congrats "sigstore authentication successful!".
BTW, the browser address is :
http://localhost:33407/auth/callback?code=ewmlw2j3k2nutnlyflkf2ihqn&state=2nOyZgZidMdwhhFcd7s9eodRZZJ

With these 2 cosigns, what I see in the docker hub is for each image, dev and staging, there are 2 images, one with original tag 0.1 and another with the tag  message digest submitted above. 
Let us put the previous one and the new one side by side for better understanding:


srranjan/reactsvccrud-dev:0.1
sha256:75445382b6607cfa56a7c6b3af0bee672dbf072f29426ee2e44396e0871387d4

srranjan/reactsvccrud-dev:sha256-75445382b6607cfa56a7c6b3af0bee672dbf072f29426ee2e44396e0871387d4.sig
sha256:831a972d95baf45f7c88080b156d6f91cbf0854e313c5145a44acb70dc9861f0

srranjan/reactsvccrud-staging:0.1
sha256:75445382b6607cfa56a7c6b3af0bee672dbf072f29426ee2e44396e0871387d4

srranjan/reactsvccrud-staging:sha256-75445382b6607cfa56a7c6b3af0bee672dbf072f29426ee2e44396e0871387d4.sig
sha256:e4efb505a4cab5c7a403087e31e40a5b4aa74f9f8c7c395f229e85483ea65e72


Perhaps, also to note is that in the old case, the digest are same (because the 2 images are exactly same), whereas in the new images, the digest are different but the signature are same. Are the signatures same because the signing personna is same??


output=$(cosign verify srranjan/reactsvccrud-dev:0.1 --certificate-identity=srranjan1234@gmail.com --certificate-oidc-issuer=https://accounts.google.com)

image_registry=$(echo "$output" | awk -F'"docker-reference":"' '{print $2}' | cut -d '"' -f 1)
image_digest=$(echo "$output" | awk -F'"docker-manifest-digest":"' '{print $2}' | cut -d '"' -f 1)
image_signed_string=$(echo "$output" | awk -F'"type":"' '{print $2}' | cut -d '"' -f 1)
image_sign_issuer=$(echo "$output" | awk -F'"Issuer":"' '{print $2}' | cut -d '"' -f 1)
image_env=$(echo "$output" | awk -F'"env":"' '{print $2}' | cut -d '"' -f 1)

echo $image_registry
echo $image_digest
echo $image_signed_string
echo $image_sign_issuer
echo $image_env

index.docker.io/srranjan/reactsvccrud-dev
sha256:75445382b6607cfa56a7c6b3af0bee672dbf072f29426ee2e44396e0871387d4
cosign container image signature
https://accounts.google.com
dev


cosign verify srranjan/reactsvccrud-dev:0.1 --certificate-identity=srranjan1234@gmail.com --certificate-oidc-issuer=https://accounts.google.com
Note : Putting below the verbose output for the above command below, just in case.
Verification for index.docker.io/srranjan/reactsvccrud-dev:0.1 --
The following checks were performed on each of these signatures:
  - The cosign claims were validated
  - Existence of the claims in the transparency log was verified offline
  - The code-signing certificate was verified using trusted certificate authority certificates



[{"critical":{"identity":{"docker-reference":"index.docker.io/srranjan/reactsvccrud-dev"},"image":{"docker-manifest-digest":"sha256:75445382b6607cfa56a7c6b3af0bee672dbf072f29426ee2e44396e0871387d4"},"type":"cosign container image signature"},"optional":{"1.3.6.1.4.1.57264.1.1":"https://accounts.google.com","Bundle":{"SignedEntryTimestamp":"MEQCIEb3k98/QejDy/oq+DLRV9pxyrLTwYb39dweC2YBLKeEAiA8YZ4zkFC7QGsUhO5IxAByHdd7UfAlXeFYbs2UcG9C8g==","Payload":{"body":"eyJhcGlWZXJzaW9uIjoiMC4wLjEiLCJraW5kIjoiaGFzaGVkcmVrb3JkIiwic3BlYyI6eyJkYXRhIjp7Imhhc2giOnsiYWxnb3JpdGhtIjoic2hhMjU2IiwidmFsdWUiOiJkYzkwMWFmNDFhZDIyMDk1YjNlYTUxMjkwZGRmMjU5ZGU4NTdhYWZjODA4ZGJhMmVkYzIwYzBlNmFmYThmM2YxIn19LCJzaWduYXR1cmUiOnsiY29udGVudCI6Ik1FUUNJRCtBSnc4YzRJYnFScVF6RGtUNm9tU1pHTDZuV0pSblE0N1dJczBDbllYVEFpQXI0YjMrYko2OTJqYXQ4YWliWmRDL0hDSlAvVHVQRUxhemZYY3VpMEt2bGc9PSIsInB1YmxpY0tleSI6eyJjb250ZW50IjoiTFMwdExTMUNSVWRKVGlCRFJWSlVTVVpKUTBGVVJTMHRMUzB0Q2sxSlNVTjZWRU5EUVd4VFowRjNTVUpCWjBsVlJEZE1XVWhTTVcweFRHRXpORWQ1WVVvM2R5dFlTMVF2Y1ZRd2QwTm5XVWxMYjFwSmVtb3dSVUYzVFhjS1RucEZWazFDVFVkQk1WVkZRMmhOVFdNeWJHNWpNMUoyWTIxVmRWcEhWakpOVWpSM1NFRlpSRlpSVVVSRmVGWjZZVmRrZW1SSE9YbGFVekZ3WW01U2JBcGpiVEZzV2tkc2FHUkhWWGRJYUdOT1RXcFJlRTFFUlhwTmFrbDVUbFJGTlZkb1kwNU5hbEY0VFVSRmVrMXFTWHBPVkVVMVYycEJRVTFHYTNkRmQxbElDa3R2V2tsNmFqQkRRVkZaU1V0dldrbDZhakJFUVZGalJGRm5RVVYzU0UwelRUbERaMWh0VG1GbE5ucEJSRFUxVDFWRlNWb3ZVbk5IVW5aS1QxUnJZbFVLTDFaMldqSk9VakpVUXpsU1ltWkJiVkZoWVM4eldpOVFOR3BFWm5oalpreFBUMWRMVm0xTWEwUTVWelJ5YzNGRWQyRlBRMEZZVFhkblowWjJUVUUwUndwQk1WVmtSSGRGUWk5M1VVVkJkMGxJWjBSQlZFSm5UbFpJVTFWRlJFUkJTMEpuWjNKQ1owVkdRbEZqUkVGNlFXUkNaMDVXU0ZFMFJVWm5VVlY1Y1dwRUNuWkZVV3hOZDNBclRHSXJiV0ZSUTNocGMzSnRUV2huZDBoM1dVUldVakJxUWtKbmQwWnZRVlV6T1ZCd2VqRlphMFZhWWpWeFRtcHdTMFpYYVhocE5Ga0tXa1E0ZDBwQldVUldVakJTUVZGSUwwSkNiM2RIU1VWWFl6TktlVmxYTlhGWlZ6UjRUV3BOTUZGSFpIUlpWMnh6VEcxT2RtSlVRWEJDWjI5eVFtZEZSUXBCV1U4dlRVRkZRa0pDZEc5a1NGSjNZM3B2ZGt3eVJtcFpNamt4WW01U2VreHRaSFppTW1SeldsTTFhbUl5TUhkTGQxbExTM2RaUWtKQlIwUjJla0ZDQ2tOQlVXUkVRblJ2WkVoU2QyTjZiM1pNTWtacVdUSTVNV0p1VW5wTWJXUjJZakprYzFwVE5XcGlNakIzWjFsclIwTnBjMGRCVVZGQ01XNXJRMEpCU1VVS1pYZFNOVUZJWTBGa1VVUmtVRlJDY1hoelkxSk5iVTFhU0doNVdscDZZME52YTNCbGRVNDBPSEptSzBocGJrdEJUSGx1ZFdwblFVRkJXa3RJTDBkemF3cEJRVUZGUVhkQ1IwMUZVVU5KUjA5ek1FbEpkRFpCVERSNE0yaDVUVWR5VW1aeFp5dElTamhqU0Rnd1NIbDRhRUpTVm5VNU5XeDFWRUZwUW1Rd2FYSlJDbVZpTW14TWVUVlJOM1JrTW1FeWEzUXpVVTV2YVc5elVrUjJjbmhsV25CSk5tNVJSbmg2UVV0Q1oyZHhhR3RxVDFCUlVVUkJkMDV1UVVSQ2EwRnFRVEVLUTBJMVF6aG5jMGRQZW10NFptWmtiMGg1TlZoc05IRkdlVUp1YkZKbmVtRndOVmhWYlZKV1pIZElUMEp4UjFCRlIxaEJlRTFTV2pCVVVXa3dkVWc0UXdwTlFXaFpZM0F3VXpnd1dHUkliREVyZWpsRVN6Y3lNU3RqWW1Kc1YyUlRTa3BwVUd0VUt6VkxlQzlxY1VWcmVURXdlbEJ3Um1KdWJsQk5PR2hJVm5OcUNtaG5QVDBLTFMwdExTMUZUa1FnUTBWU1ZFbEdTVU5CVkVVdExTMHRMUW89In19fX0=","integratedTime":1728858320,"logIndex":139752728,"logID":"c0d23d6ad406973f9559f3ba2d1ca01f84147d8ffc5b8445c224f98b9591801d"}},"Issuer":"https://accounts.google.com","Subject":"srranjan1234@gmail.com","env":"dev"}}]


cosign verify srranjan/srranjan/reactsvccrud-dev:0.1 --signature srranjan/reactsvccrud-dev:sha256-75445382b6607cfa56a7c6b3af0bee672dbf072f29426ee2e44396e0871387d4.sig --certificate-identity=srranjan1234@gmail.com --certificate-oidc-issuer=https://accounts.google.com


The above command will also be successful with similar result if you chose reactsvccrud-staging:0.1.

Essentially, I found the hard way that you need not fiddle with options like --signature or --key.
Rather, the following error shows that if you have a valid docker image but without signauture, you will get failure:
cosign verify srranjan/reactsvccrud:latest  --certificate-identity=srranjan1234@gmail.com --certificate-oidc-issuer=https://accounts.google.com
Error: no signatures found
main.go:69: error during command execution: no signatures found

Similary, you will get error if you pass wrong values for -certificate-identity and --certificate-oidc-issuer etc.


END ONE TIME
Now, with everything configures in earlier sessions, if coming back again:
minikube start
To see all harness components in the minikube:
kubectl get all  --all-namespaces

To the best of my understanding, to connect to my SaaS account:
harness login --api-key pat.BaA4aTv7SR66lhdqfm0HVg.670ae68f9d3fc80da552b3b4.fOF8V37hdhzReHDDNbZt --account-id BaA4aTv7SR66lhdqfm0HVg
Welcome to Harness CLI!
Login successfully done. Yay!

Now, to see the SaaS view, again use Chrome with this address:

https://app.harness.io/ng/account/BaA4aTv7SR66lhdqfm0HVg/module/cd/orgs/default/projects/default_project/gitops/applications/gitops-application?agentId=harnessagent&tab=ResourceView

2. Trying chaos:

Harness chaos using gmail account

https://app.harness.io/ng/account/BaA4aTv7SR66lhdqfm0HVg/module/chaos/orgs/default/projects/default_project/dashboard

Select a cluster
New env: rajenv

Preprod
New infrastructure: rajinfra

Opted for direct K8 connection (rather than cloud providers), let us see whether minikube will work!!

rajcluster

Credential of a harness delegate

Install new delegate

Opting for helm-delegate

helm repo add harness-delegate https://app.harness.io/storage/harness-download/delegate-helm-chart/
helm repo update harness-delegate

helm upgrade -i helm-delegate --namespace harness-delegate-ng --create-namespace \
  harness-delegate/harness-delegate-ng \
  --set delegateName=helm-delegate \
  --set accountId=BaA4aTv7SR66lhdqfm0HVg \
  --set delegateToken=YzI0YTFmNTQ4N2Y0MzBmNTFiYmNhOWMyZThjMGRkOTQ= \
  --set managerEndpoint=https://app.harness.io \
  --set delegateDockerImage=harness/delegate:24.10.84104 \
  --set replicas=1 --set upgrader.enabled=true

Release "helm-delegate" does not exist. Installing it now.
NAME: helm-delegate
LAST DEPLOYED: Sun Oct 27 15:37:36 2024
NAMESPACE: harness-delegate-ng
STATUS: deployed
REVISION: 1
TEST SUITE: None

I get "Verify" success, saying I have successfully installed the delegate.
At this stage, I wonder how this delegate is different than harness agent.

At this stage, I see a lot of objects in the namespace of harness-delegate-ng. So far so good.


kubectl create namespace rajns

How would you like us to create Application Maps and Chaos Experiments for you?

I chose Beginner and not Expert.

Click Go! button.

I think it will require a long period of involvement to come to this level of experimentation. For now, deleted the project name 
at SaaS site and also deleted all resources in minikube. May be later.


