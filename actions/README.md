I. Github actions
https://docs.github.com/en/actions

https://docs.github.com/en/actions/use-cases-and-examples/building-and-testing/building-and-testing-java-with-maven

https://github.com/srranjan/bankofantarc/actions/runners

Clicked New runner
Clicked New self hosted runner

cd ~/Downloads
mkdir actions-runner && cd actions-runner
curl -o actions-runner-linux-x64-2.320.0.tar.gz -L https://github.com/actions/runner/releases/download/v2.320.0/actions-runner-linux-x64-2.320.0.tar.gz
tar xzf ./actions-runner-linux-x64-2.320.0.tar.gz
./config.sh --url https://github.com/srranjan/bankofantarc --token ABK4AROTOHM2TIWDARXVUVTHE7ULQ

runner group: default (just Enter).
name of runner: rajrunner
Label: rajlabel
name of work folder: Enter for default _work

It looks a svc.sh is created.

However, I don't know what is the use of above.
The actual fun happens due to the yaml file in .github/workflows folder.

For manual trigger, I might have to learn something called workflow_dispatch for yaml file.

on:
  workflow_dispatch:
 


For secrets set up:
Go to your GitHub repository.
Click on "Settings".
In the left sidebar, click on "Secrets and variables", then select "Actions".
Click the "New repository secret" button.
Enter the name (e.g., QUICKSTART_DOCKER_USERNAME and QUICKSTART_DOCKER_PASSWORD) and value (your Docker Hub username and password).



II. Gitlab actions

https://gitlab.com/gitlab-examples/maven/simple-maven-example

rajgroup
Project name: rajproto
Project will be created at
https://gitlab.com/rajgroup1254745/rajproto
No template selected.

IDE:
https://gitlab.com/-/ide/project/rajgroup1254745/rajproto/edit

git remote set-url origin https://gitlab.com/rajgroup1254745/rajproto

GitLab uses the SSH protocol to securely communicate with Git. When you use SSH keys to authenticate to the GitLab remote server, you don’t need to supply your username and password each time.

ssh-keygen -t rsa -b 2048 -C "Rajiv keys for baremetal1"

Entered for default id_rsa
Passphrase is my usual linux root password itself.
https://docs.gitlab.com/ee/user/ssh.html

Created an id_rsa and id_rsa.pub, and used the latter to enter at the site.

Need to do cloning very carefully between different systems, don't mix, just us cp -R
git clone https://github.com/srranjan/bankofantarc

git clone https://gitlab.com/rajgroup1254745/rajproto

Now, do this:

cd rajproto
mv README.md  README_pristine.md
cd ..
cp -rf  bankofantarc/* rajproto/.
cd rajproto

git remote add origin https://gitlab.com/rajgroup1254745/rajproto.git
git branch -M main
git push -uf origin main
 
git add --all
git commit -m "First push really"
git push -uf origin main
srranjan1234/Simplest to remember

Changes to env:
Settings -> CI/CD -> Variables
DOCKER_REGISTRY
index.docker.io/srranjan
DOCKER_IMAGE

DOCKER_PASSWORD
(srranjan/ Simplest to remember)


DOCKER_USER

One error in final push to docker.io:

$ docker push "$DOCKER_REGISTRY/$DOCKER_IMAGE:latest"
The push refers to repository [docker.io/library/reactsvccrud]
1a63681bd581: Preparing
4c919843d250: Preparing
800345997b32: Preparing
85671a8f886f: Preparing
7c25e6621225: Preparing
63ca1fbb43ae: Preparing
63ca1fbb43ae: Waiting
denied: requested access to the resource is denied
Cleaning up project directory and file based variable

https://docs.gitlab.com/ee/user/packages/container_registry/
??

Most probably, the error went away and successful deploy to docker hub happened after I changed the value of DOCKER_REGISTRY to docker.io/srranjan

{
https://docs.gitlab.com/ee/ci/secrets/hashicorp_vault.html

https://docs.gitlab.com/ee/tutorials/create_register_first_runner/index.html

https://docs.gitlab.com/ee/ci/quick_start/index.html

https://docs.gitlab.com/ee/ci/quick_start/tutorial.html
https://docs.gitlab.com/ee/ci/examples/index.html#cicd-examples


https://docs.gitlab.com/ee/tutorials/create_register_first_runner/

https://gitlab.com/rajgroup1254745/rajproto/-/learn_gitlab

}

III. More gitlab.

After successful CI in II, I venture more in gitlab.
Most probably, .gitlab-ci_v1.yml can be considered the state of things at II above ( a successful CI till push to docker hub).

First, I did was to build a capability of using the docker image pushed to docker hub to be used to run CRUD in the new containers folder here (along with 
a little use of mysql folder). That exercise is captured in the README.md in the containers folder ( and should work in non-gitlab scenarios too).
Additionally, I also have a context path with /version added to the code base so that newer versions of the code can be tested, if needed.

git remote -v

git add --all
git commit -m "Some meaningful comment"
git push -uf origin main
srranjan1234/Simplest to remember

.gitlab-ci_v2.yml goes a little beyond v1 to successfully include SAST and dependency scan. 

Begin Observations with successful v2 pipeline Job

Pipeline has probably 3 stages - build, test and deploy (Sequential)
Test has probably 4 parallel stages (or is it jobs): gemnasium-dependency-scanning, gemnasium-maven-dependency-scanning, semgrep-sast, test
Theres is Secure -> Vulnerability Report (1 Critical, 11 High, 13 Medium etc., each with cve identifier etc)
Then there is Secure -> Dependency list etc.
Probably the following tut can further help to drill down:
https://docs.gitlab.com/ee/tutorials/dependency_scanning.html


End Observations with successful v2 pipeline Job



