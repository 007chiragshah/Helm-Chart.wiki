## What helm is ?

<img width="581" alt="1 helm" src="https://github.com/007chiragshah/Helm-Chart/assets/131476637/489bb111-aa8d-48d9-a139-1b4300290967">

- In this lecture, you will learn what Helm Packaging Manager is if you have installed software on any operating system, then you already know what a 
  packaging manager is on Windows.
- We have the Windows installers on Linux, we have apt yum and if you have worked with Nodejs applications, then you know, npm the node packaging 
  manager.
- All these packaging managers will take the package.
- We want to install all the software we want to install as a parameter, and they will do the installation for us.
- Not only that, they can even upgrade that software to the latest version as the versions come in.
- And if we want to uninstall that package, at some point, we can do that.
- Using this packaging managers Helm is one such packaging manager, but the world of Kubernetes. Helm works with charts.
- charts are like packages in the world of helm.
- These charts will have all the template files and the configuration required to create Kubernetes resources.
- You can use a single command to pull the chart you want, for example, if you want to install Apache onto Kubernetes cluster, here is the command helm 
  install.
- Apache is the name of the release or the installation bitnami slash apache points to the bitnami repository on the internet.
- These repositories can live on the internet or within your organization.
- Where that charts Live, it pulls that chart, takes all the templates and the values in their chart, and it will create the resources, send those 
  resource file to Kubernetes, which will eventually create the Kubernetes resources under the namespace you provide, all with a single command.
- If you want to do upgrade at a later point in time, there is a later version of Apache available.
- Use the helm upgrade command. You can also roll back.
- Helm maintains revisions for us so if you are not happy with the latest upgrade, if it is buggy, you can always roll back to the particular version.
- Last but not the least, you can simply uninstall the deployment by using the Helm Uninstall command that will clean up all the resources that are 
  created on the Kubernetes cluster, the deployment services, secrets, etc. With that single command, they will all be gone.

***

## Why Helm ?

<img width="577" alt="2 helm" src="https://github.com/007chiragshah/Helm-Chart/assets/131476637/31740011-ae4f-4fef-860b-db51ae1fde7f">

- In this lecture, you will learn why we should use Helm or the advantages of using Helm.
- Helm simplifies the Kubernetes deployment process by abstracting out all the complexity.
- We as a developer If we are asked or DevOps engineer, we are asked to install MongoDB application to the Kubernetes cluster will have to understand 
  and create all the resources that are required to configure containers, networking volumes, etc., which can be overwhelming.
- We then hand over these files to the kubernetes API server, which will create the resources for us using helm.
- All this can be accomplished with a single command helm will pull a MongoDB chart from a centralized chart repository.
- And then it will do the installation for us with a single command.
- This MongoDB chart will have all these template files already in it, and also it comes with default set of values which we can override if required.
- The MongoDB experts are the MongoDB chart.
- Experts create these charts for us.
- If we are working with MySql Database, the MySql experts will create these charts for us.
- We don't need in-depth knowledge or understanding of how MongoDB works or how MySql works to install that application to the kubernetes cluster.

<img width="581" alt="3 helm" src="https://github.com/007chiragshah/Helm-Chart/assets/131476637/41997c29-4a5e-458c-9a85-e2e0d19485ab">

- Helm maintains a revision history as we do installations and upgrades.
- Helm will create a revision for us and it will store all the templates and configuration information used for that installation or upgrade to a 
  particular location, as we will see in lectures later on.
- And as you do upgrades, it will create another revision for it.
- For example, we have changed the service and config map.  Now we want to update.
- We want to upgrade what ever is there on the Kubernetes cluster. You simply do a upgrade.
- You don't have to do the complete installation again as you do that upgrade and will create revision to it will store all the new templates or the 
  changed templates to the location as a revision too and then you changes the deployment.
- Another revision will be created the advantage at any point.
- If you want to revert to a particular revision, we can easily do that because Helm maintains the revision history and all the templates and 
  configuration used for a particular release, installation or upgradation.


- Third, and very important dynamic configuration when we work with Kubernetes directly to do our deployments will how to create all the yaml files, 
  which are static.
- They do not accept any values.
- Dynamically, we can't pass any parameters dynamically to these static yam files and we repeat this across upgrades and also we repeat these files 
  across projects.
- Thanks to helm. Helm gives us all these files as templates when we create a chart.
- All these files are generated and they will have placeholders for parameters.
- Helm uses another file called Values.yaml, using which we can pass parameters to this template files.
- The combination of these templates undervalues.yaml will be used by Helm to generate the final yaml that will be sent to Kubernetes.
- We will learn all this in detail in lectures later on.
- So all the boilerplate resources, all the boilerplate resources we have been creating over the years will be gone.
- Once we start using helm, it adds dynamism to the templates we work with.
- Third is consistency, which is very important when it comes to Kubernetes cluster.
- When we use packaging managers, we do all the installations and upgrades through the packaging manager.
- We don't have to tweak anything directly. Same with Helm when we use Helm to do Kubernetes.
- Installations and upgrades will not go to the Kubernetes cluster and change the resources.
- If we want to do an upgrade, we simply use the helm upgrade command so we can always be sure that whatever we have locally in the chart is always 
  consistent with what is deployed in the Kubernetes cluster.
- We don't have to worry about the inconsistency between what we have and what is there on the cluster.
- Helm is very intelligent when it comes to deployments, when we directly work with Kubernetes, we'll have to mention the order in which the resources 
  should be created.
- Example config map secrets should be usually created before deployment and services, and we need to provide this information to Kubernetes. But Helm 
  is intelligent.
- It knows the order in which Kubernetes resources should be created, and it will automatically do it for us.

<img width="549" alt="4 helm" src="https://github.com/007chiragshah/Helm-Chart/assets/131476637/d8235109-46c6-4ec7-af1c-94737e06d10d">

- Helm also gives us lifecycle hooks, if there is any work which is not directly related to Kubernetes, but it has to be done during the installation 
  or upgradation helm allows us to write hooks that can be hooked into the lifecycle events like installation, upgrade uninstallation tests, etc. 
- This could be writing data to database, backing up a database or making sure that the Kubernetes cluster is in a required state.
- Before we do a installation, such work can be put into a hook and it can be hooked into the helm Installation upgradation uninstallation lifecycle.

<img width="577" alt="5 helm" src="https://github.com/007chiragshah/Helm-Chart/assets/131476637/973e9366-1077-4f9c-ad4a-0de09fbb035f">

- Last but not the least, security, Helm has inbuilt support to ensure that the charts that are downloaded from the central repositories are secured.
- The charts can be signed using cryptography and hashes can be generated.
- And when we install these charts, we're pulling them from the central repos.
- Helm will verify that these charts are really from the source we are expecting and they are not tweaked by any hacker.

***

## Charts and Repos

- Repo URL --  https://bitnami.com/stacks/helm
- Source of Repo --  https://github.com/bitnami/charts/tree/main/bitnami

***

## Install Helm

- In this lecture, I will show you how to install Helm on your machine to do that, launch your web browser and search for helm install.
- Go to the very first link which says installing helm that will take you to 'helm.sh' Helm is written in Google Go programming language, which is a 
  compiled language so you can download the binaries for your operating system and start using it.
- That's the first way of installing helm if you scroll down.
- It allows you to download and install helm using a script as well, that is the second way, then the recommended and easy way is to use the packaging 
  manager for Mac OS.
- If you are on Mac, you can use homebrew.
- You should have homebrew installed.
- Once you have a homebrew, you can simply go to the command line and execute brew install Helm that will install and set up helm for you, and you'll 
  be able to use Helm from your command line for windows.
- Similarly, you have chocolatey is the package manager.
- You should have a chocolatey install if you don't have it already on windows.
- I recommend you download and install Chocolatey, i cover this in my devops course as well.
- Once downloaded, you can simply execute 'choco install kubernetes helm' that will install helm for you on windows, and it will set it up so that you 
  can use it right away.
- For Linux, you have very similar packaging manager as well.
- So once you install helm, you go to the command line, execute 'Helm --help'. 
- And if you have successfully installed it, this is what you should see.
- How does helm know about the Kubernetes cluster?
- Thankfully, Helm uses the same config file, which kubeCtl Command uses.
- So if you are already working with the kube cluster, which you are expected to, you already have kubeCtl install.
- Whichever config file Kube Ctl uses will live under your user directories.
- .kube folder under your user directory, you have a .kube folder, which have the config file open that up.
- This will be the same config file helm will use.
- This is where it will get that cluster information from.
- For me, I'm using Mini kube as my cluster, so it will fetch these details, connect to the cluster and do all the chat installations, etc., as you do 
  in the next few lectures.
- So for you, if you are using mini queue, it will look very similar.
- If you are connecting to another Kubernetes clustehelm will work with that by looking at this file, if you don't want helm to use this file, you can 
  always override it by setting the kube config environment variable.
- So this kube config environment variable is what helm will first look for, which will point to a config file.
- If not, it will try to find this config filed under the Dot kube folder.
- So the recommended way is to use kube Ctl to create a config for your cluster and helm will automatically start using that.

***

## Helm Repo Commands
- https://github.com/007chiragshah/Helm-Chart/blob/main/helm+install+commands
