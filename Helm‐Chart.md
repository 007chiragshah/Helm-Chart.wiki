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


***

## Install tomcat with helm
- To install the tomcat package with helm we need to run the command - 'helm install tomcat bitnami/tomcat'.
- It will install the tomcat package and when you run the command you got the set of instruction, so copy all the instructions.
- We can use that instruction to login into the pod and access them

***

## Using same Installation name
- In the previous lecture, when you have use the helm install command, you have given an installation name and then the chart you want to use, and I 
  have mentioned that this name here should be unique within the namespace.
- Right now, it is using the default namespace in my Kubernetes cluster.
- So if I execute the same command again, I will get a error.
- And the error says cannot reuse a name that is still in use.
- We either have to delete this installation, which you will learn later or use a different namespace, it makes sense to use a different namespace.
- kubectl create a ns a namespace. Call it Team two.
- This is for other team, so the namespace name is team two enter and we have a namespace created, now get that previous command, helm, install and use 
  either --n for namespace or --namespace.
- Either of those two will work --n or --namespace view the namespace name, which is Team two, and give the same name which is mydb hit enter this time 
  we shouldn't see an error.
- There should be another installation.
- As you can see, another deployment or installation has happened for us and you see the same information which you have seen earlier.
- But this time the new deployment happened in a different namespace, but with the same name.
- See, my DB is the name, but if you look at the namespace it is team two, earlier this namespace was default.
- So remember, the installation name should be unique per namespace.

***

## List and Uninstall

- In this lecture, you will learn how to list all the packages that are installed onto the kubernetes cluster and also how to uninstall a package or 
  deployment.
- To do that, we are going to use Helm List and enter and you see a lot of details about the installation you have done, starting with the name of the 
  installation, which is mydb the namespace by default this command helm always goes against the default namespace, which is there in your kubernetes 
  configuration.
- Next revision.
- We have only installed this once we haven't done any upgrades or anything, so the revision is one.
- Then when was it last updated
- The date and time of it.
- The status right there, it says, deployed.
- The chart that was used is MySql, and the chart version is also there.
- Then the app version, this is the MySql server version.
- This is the chart version, chart name and version, and this is the actual MySql server version.
- Now, if you want to fix the same information for a particular namespace you use Helm List -N or --namespace, either of those two 
  can be used --namespace space The namespace name, which is Team two, this is the namespace which we have created and used earlier enter 
  and that will show you the installations in that namespace.
- The name is mydb the namespace is team two not default anymore.
- So that is how you can list and see the installations and their details next to delete a particular installation or to uninstall a package from the 
  cluster you use helm uninstall.
- And then the package name, which is mydb the installation name, whatever you have given.
- Again, this command will go against the default namespace, and that's gone.
- Now, if you do a cube ctl get pods. That pod would have been terminated.
- As you can see, there is only one pod now, which is a client pod.
- The MySql server pod itself, which you have installed through the Helm Install Command earlier, is gone.
- And if you want to delete it from a particular namespace, do a Helm list.
- Go to the previous command helm list --namespace team two this guy still has the installation.
- If you want to delete this, you will use helm uninstall.
- The name mydb -n Space team two, so this time this installation within this name Space team two, will be un installed.
- So it's that simple helm list, helm, uninstall and optionally, if you have namespaces, you use -n or --namespace.

***

## Providing Custom Values

- When we have install the MySql package earlier, we have use the default configuration which gave us a generated password.
- In this lecture you will learn how to pass custom configuration
- When we install packages using helm charts, we are going to set our own password instead of using the default generated password.
- To do that, go kill your mini kube.
- If it is up and running, clean it up.
- We are going to start with a new cluster so you can do a mini kube delete that will delete the current cluster will start a fresh.
- Once deleted mini kube start. That will take a few seconds.
- Mini kube is up and running.
- We have a kubernetes cluster, go to another command line and execute helm
- Install my db is the name of the installation bitnami/mysql is the package space to pass a custom configuration.

<img width="490" alt="helm 6" src="https://github.com/007chiragshah/Helm-Chart/assets/131476637/05d2d03e-9bfe-47ff-9a53-fd884512c2a4">

- We use --set and the name of the configuration to set a password. auth.rootpassword.
- This is the root password that will be set when this mysql server is installed. Test1234.
- This is one way of passing in custom configuration, but this is not the recommended way.
- The recommended way is to use a property file, which is a yaml file.
- So instead of setting it using --set option, you will use --values option to play around on your machine to set one or two 
  properties.
- Set is okay, but the recommended approach is to use hyphen hyphen values and pass in a values.yaml.

<img width="376" alt="helm 7" src="https://github.com/007chiragshah/Helm-Chart/assets/131476637/0be16e4c-f3b7-4e78-9364-39b879bc44e7">

- So lets create this yaml file by going to your text editor.
- Save it as values.yaml. That's the convention. For me.
- I'm going to save it under my documents.
- So on the command line it would have been auth.rootpassword But when it goes to the yaml file. This is how the structure is.
- It will become a subfield or element.
- So under auth we have another field called root password, auth colon.
- Then give a tab space on the next line colon within double quotes
- The password I want for the root user is test1234.
- Once our my SQL Server pod is up and running, this is the password that will use from the client pod to connect to that my MySql.
- Server as a root user save it, go to the directory wherever you have created it.
- For me under my documents I have a helm folder within which I have values.yaml So copy that path on windows.

<img width="495" alt="helm 8" src="https://github.com/007chiragshah/Helm-Chart/assets/131476637/0fd06250-a641-4cf1-8331-9179f16c6d74">

- You can grab this from Explorer. Go to your command line --values /Path-to-file/values.yaml. So this is how you provide a custom configuration for a 
  particular package.

***

## Helm Upgrade
- In this lecture, we will learn how to upgrade an existing installation or release to do that, execute helm repo Update. This command will fetch the 
  latest charts by going to the repository.
- So what ever charts you have on your local, it will fetch the latest versions of those charts, and it will update the local cache with the changes if 
  there are any in the remote repository hit enter.
- It has connected to the remote repository, and it is fetching all that chart information from that if there are any updates.
- And it has updated successfully now to update the MySql installation we have.
- If you say Helm List, we have only one installation, which is my db.
- The revision of it is one right now because we have only done installation. We haven't done any updates to update the MySql chart.
- Execute Helm status mydb because when we have installed the mydb, it has given us various commands that you have tried out already at the end of it.
- It also gives you the information that is required to update it. So copy that portion.
- here is Helm Upgrade for updating this chart, as you can read from here.
- Obtain the password as described on the administrator credentials section and said the root password.
- So for upgrading a mysql chart, we always need to pass the root password.
- That is the reason the helm upgrade command. Uses --set auth.rootPassword and then the root password, and if you want to update any other 
  configuration, you are welcome to pass that configuration using --set or by using the values file.
- But the root password is mandatory in case of my sql chart upgrade is not my sql installation upgradation.
- This namespace is not required.
- You can take that out. Go to the command line.
- Clear this up, you can go back to the previous installation command that you would have used. keep going up all the way to the installation command.
- See that guy helm install, which uses the values dot yaml instead of using hyphen hyphen set.
- I'm going to use the values dot yaml, which already has the password instead of install this is upgrade.
- So now when we execute this command, the upgrade command will try to use the latest charts that are available on our machine.
- And also in addition, you can pass whatever configuration you want if you want to change the default configuration that you have used or any 
  configuration that you have passed in the values dot yaml, you can update it so you can add more here.
- You can add other MySql properties that are available for that chart, and all that information will be upgraded.
- Helm at this point will update, and it will show you all that information that was shown to you during installation.
- So that update is complete. How do you know? Here Up top, you can see the revision now is two its not one. Its says status is deployed.
- Helm is intelligent enough to only push those changes to the Kubernetes cluster that are required if there are no updates to the chart version that 
  we are using.
- It won't send all the changes, so Helm will generate the Kubernetes templates.
- It will compare them to the old templates that are already there, and only the changes that are required will be pushed to the Kubernetes cluster, 
  saving us time and resources.
- So in this case, if you have added any new configuration here, only those will be pushed and the chart has changed from the previous version Those 
  changes will be pushed to the Kubernetes cluster, so that is how we do.
- Now you execute helm status, my db, you will see the same status.
- And if you see helm list, see that revision. It is two.
- We have done one upgrade like that.
- We can have any number of upgrades changing the configuration or changing the chart version itself by pulling the latest charts from the remote 
  repository.
- If you don't pass in any configuration, if you simply do upgrade like this without any configuration, then it will use the default configuration.
- It won't use the configuration that was used during installation unless you provide it manually like this. Using --values or using --set or helm 
  gives you another shortcut --reuse-values.
- So helm stores and maintains the values during the installation on the server.
- It will fetch those values and it will automatically use them for you during the upgrade.
- So remember, if you do not provide any configuration, then helm will use the default configuration It won't use the configuration that you have used 
  during installation.
- If you want to use that, you either use --values or --set or --reuse-values.
***

## Release History
- In this lecture, I'll briefly introduce you to how Helm maintains the release records as secrets in the kubernetes cluster, we'll come back to this 
  topic in a section later on.
- Execute, helm list or ls, ls is a shortcut for list, and we have only one installation, now execute. Kubectl get secrets and you can see there are 
  two secrets for the MySql installation we have done through helm, and there are two more secrets for the same installation for each version.
- There is a secret here when we first installed mySql package using helm.
- This got created and then other secret got created when we upgraded the application. 
- Every time we do a upgrade It will create a secret here, and this is nothing but a release record.
- This secret record will have the entire information about that installation.
- That is how helm maintains the record data will revisit this again when we learn about rollbacks in the next section.
- For now, I wanted you to know how helm maintains the record data.
- When you do a installation or when you do a upgrade, it will create a new secret in a kubernetes cluster.
- And if you uninstall 'Helm uninstall mydb' not only the installation will be gone, but also all this version information will be deleted.
- When we do a helm uninstall, if you want to retain this information for rollback etc, which you will learn in section later on, you can use a flag 
  called --keep-history like this 'Helm uninstall mydb --keep-history'
- Hisory in earlier versions of Helm Before 3.0, this was the default. But many users didn't want to keep the history.
- So now the default is if you don't use --keep-history option.
- If you simply do a helm, Uninstall mydb along with the installation uninstallation. This release information will also be gone.
- Let me show you that helm uninstall mydb.
- So there, if you do a 'helm ls' now, The installation is gone.
- Not only that, if you execute kube ctl get secrets, we see only the default secrets. All that information is gone not only the MySql package details 
  were installed, but also the release information is gone.

***

## helm release workflow
- First, it will load the entire chart, and if the chart has any dependencies as you will learn in sections later on, it will load up all those 
  dependencies as well.
- It will parse the default values.yaml.
- It will take the values you provide, override the default values with those generate the template
- yaml's using those values by substituting those values in the template, and then it will parse those yamls into Kubernetes Objects validate those 
  objects against Kubernetes schema to ensure that they are okay to create a pod
- They are OK to create a deployment service, etc. to ensure that they are complying with the kubernetes schema.
- And then it will generate the yaml, which is compliant with kubernetes, hands it over to kubernetes and that's the result.
- You see finally on your Cluster.

***

## helm --dry-run
- This command is used to check what installation is going to be done.
- if we use --dry-run along with any command at end then perticular that command will not make any changes as it will just give the output what 
  actually that command will do.
- Example -- helm install tomcat bitnami/tomcat --dry-run
- Mainly used for the debug.

***

## Helm Template
- In this lecture, you will learn how to use a helm template Command, before we go ahead and use it, let's see why we need it.
- The helm team has introduced the hyphen hyphen dry run option so that we can debug and see if the templates that are getting generated are okay for 
  an installation or upgrade.
- But several teams are projects have started using these templates for a different purpose altogether.
- They were copying these templates that were generated by the dryrun and they were using directly with kubectl Command.
- They were taking these templates using these with kubectl commands of their own and submitting these to the kubernetes so that it will create the 
  required resources.
- But they will have some issues when they do it, because the dry run command will include some non yaml syntax or elements into these templates that 
  get generated.
- Also, The dry run can be used for both installation and upgradation.
- So here, instead of helm install, I can say Helm Upgrade once I have an installation, and this upgrade output will be completely different from 
  installation because only the differences will be generated, which can be very confusing.
- And thirdly, the dry run, although it is a dry run, it will still validate these templates.
- By communicating with the Api server on the Kubernetes cluster, it make sure that these templates are OK by validating these against the api sever on 
  the Kubernetes cluster, so we need access to the Kubernetes cluster.
- The connection information should be there on your local configuration for this command to work, to avoid all of that and to make the life of ours 
  easy.
- Helm has given us the helm template command 'helm template mydb bitnami/mySql --values /path-to-file/values.yaml, hit enter the helm template also 
  goes through the first four phases just like the dry run, but it differs in several ways.
- I'll explain some of those ways in this lecture, and in the next lecture, we see the differences again.
- So you can see that it doesn't have the release information, release notes, etc which you havecseen earlier.
- It just has the template information.
- Not only that the helm template command never communicates with the kubernetes api server it doesn't validate these templates, so it doesn't need a 
  active Kubernetes cluster to work.
- This is great for your ci cd tools where you don't have access to a kubernetes cluster, but you still want to generate these templates and use them   
  on your own at a later point in time.
- Using Kube Ctl Command and the helm template always acts like a installation.
- It doesn't work differently for installation and upgrades, always generates templates, just like a new installation.
- And if the charts have any Kubernetes functions or functions that fetch the data from the Kubernetes cluster on the fly, those functions will be 
  replaced with default values. 
- In the next lecture, We'll go through the differences between the dry run and the template one more time.

***

## More on release record

- In this lecture, we'll dive a little deeper into that.
- To do that, create a installation or execute installation using helm install mydb bitnami/MySql --values path-to-yaml/file.yaml enter that will do the 
  installation for us as soon as the installation is complete.
- If you execute helm ls, you can see the installation.
- No surprises execute kubectl get secret and you see the secrets not only the secrets of the MySQL database, but also a secret that was generated by 
  Helm for this installation.
- This secret internally will have all the template information and the meta data about the installation.
- So at any point, if you want to do the same installation again on the Kubernetes cluster, this information is good enough.
- It has all the Kubernetes templates that are generated as a result of the helm install command.
- Now, if we do a upgrade, one more secret will be created. That is how the versioning is done.
- So let's do the upgrade. Take the previous install command, go all the way back to install and change it to upgrade, and we'll change value in the 
  values yaml before we executed upgrade.
- Go to the values yaml file.
- Right there, I had one more property say image Colen Pull policy, P capital policy, this is the image pullpolicy for Kubernetes.
- say always pull the image always, even if it exists.
- Go back to the command line enter And the upgrade will happen, there we go, upgrade has completed clear it up, execute the kubectl get secret.
- This time you see one more secret. See this guy here.
- So this is the secret that was created as a part of the upgrade.
- That is how the versioning is maintained, and this guy will have the entire information about that upgrade.
- All the templates that were created as a part of that upgrade. Will live decode it or encode it inside of this secret for us.
- Let's peep into it by using kubectl get secret the name of the secret.
- Let's start with the first one.
- Copy that secret name and Paste it at the end of it -O yaml.

![helm-1](https://github.com/007chiragshah/Helm-Chart/assets/131476637/01c4fcaa-65e3-4f54-89a7-4c3add140be6)

- all this is encoded. See this All this is base64 encoded information about the templates that were generated, which, when given to Kubernetes, will 
  result in creation of  all the objects that are required for that particularchart. And here you see the metadata.
- It has the name space, and it also has the version information for the installation.
- It was the first time, so version is one.
- This is where all this information is coming from.
- Then we execute Helm List. Helm get which you will learn later on.
- All that information is fetched from these secrets.
- Let's try one more command Kubectl get secret.
- Kube gets secret one more time, but this time I want to see the second secret information, Copy the name of that Paste it at the end add -o yaml format 
  enter you'll see again.
- This here is the template that is encode it, which can be decoded if you want to.

![helm-2](https://github.com/007chiragshah/Helm-Chart/assets/131476637/2c1c98d7-17fd-44c6-84bc-af7f710fd095)

- It internally is z zipped encoded and all that you can unzip it and all those comments are available on the internet if you want to try it, but we 
  rarely need that. And here the main thing Look at the version.
- It is version two and we did a upgrade.
- The version was upgraded to two.
- All that information is coming from here when you execute helm ls.
- The information you see is from this secret file that is where all that is maintained for us at any point.
- If you want to go back to a particular version le me execute that, kubectl get secret.
- So if you want to go back to this particular version, that is possible thanks to the template information being available in the secret, we can create 
  a Kubernetes cluster using the templates that are in these secrets, as we learn later on, when you learn rollbacks and more.

***

## helm get

- When we execute a helm ls command, we get the information about a particular release, which is the very minimum information.
- If you want to know more details, we can use the helm get so helm get offers a set of sub commands starting with Notes and then the installation name, 
  which is mydb.
   -  helm get notes mydb
- I want to get the release notes of this installation.
- You will see just the release notes, which you usually see at the end of the installation.
- So this is very handy if you want to get the release notes and use some of these commands from the release notes to launch pods, etc..
- Let's use one more.
   - helm get values mydb
- this will show all the values you have used, the custom values you how used are provided through--set are the values.yaml File, Helm Get Values the 
  installation name enter the last installation.
- These are the values that you have provided through the custom values.yaml file.
- It only shows the values we customize, not the default values.
- If you want the default values, you can use --all at the end.
   - helm get values mydb --all
- This will give you a ton of values.
- All the values for that chart see that there are so many values that can be customized.
- You can pass custom values for all of these or at least most of them clear it up.
- And if you want to check the values, see how used for a particular version.
- Here we have two versions or for our particular revision.
- You use --revision, one that will give me the values I have used during installation for the very first revision.
- As you can see, it only has the auth root password test.
- It doesn't have the image policy that we have set later on.
- Take the command again. Instead of revision one, I say Revision two.
- This time I see both the values because during the upgrade, when it has changed the revision two,
- we have provided both these values.
- So all this is coming from the Kubernetes secrets that is where the release record is maintained for us.
- One more useful helm get sub command is helm get manifest my DB.
   - helm get manifest mydb
- This will fetches the manifest for the current release.
- As you can see, it has the entire template information that will be sent to Kubernetes so you can grab this use the KubeCtl Command and start creating 
  Kubernetes resources if you want to let me clear that up, take the previous command. You can also specify the revision here.
   - helm get manifest mydb --revision 1
- '--revesion' if you want to know the manifest for a particular revision. Use this option.
- View the revision one that was during installation that was the template that was used or the manifest that was used Revision 2
- This is the manifest that was prepared and given over to Kubernetes.

***
## Helm History
- In this lecture, you will learn how to use the helm history command helm history will show us the history of the installations and upgrades.
- That is the release history Helm history mydb Will show you that there are two versions one when we installed it, the second version was created when 
  we updated it.
- Let's do one more installation.
- Helm install my web server Bitnami/Apache.
- I want the Apache Web server to be installed on to the Kubernetes cluster that will do it.
- It says revision one in it gives a lot of release notes that we can use to access that server.
- Let's try to upgrade and see what happens.
- Helm upgrade, and I'm going to provide an invalid value here, --set image.pullpolicy =test, so the image pull policy is a value 
  that will be used by Kubernetes to decide on how it should pull the image from a repository like the Docker repository.
- So here, instead of passing a valid value, which you will see what the valid values and I am passing invalid values in test hit enter and this upgrade 
  will fail with a error
- There we go it says upgrade failed.
- What is the reason unsupported value, test supported values are always, if not present, never.
- These are the valid values that we can pass for Image pull policy value.
- Now, if you helm execute helm history, my web server, it will show you the history, not only the revisions, but also the error information, even when a 
  upgrade or installation fails.
- The version and history for it will be maintained. That's the beauty of helm history and helm versioning.
- So this was the successful one but here the version got updated to two, but the upgrade never finished successfully clear it
- If you execute a kubectl get secret.
- You will see that there is a secret for version one. This was a successful one.
- This is the failure in the next lecture when you learn rollbacks and You will see why this is important.

***

## Helm Rollback
- In this lecture, you will learn how to roll back to a certain version to do that, execute helm history myweb-server.
- It shows you that this version has failed.
- Now we want to roll back to version one so that our cluster has valid Apache that can be used and it's in a good state. For that to happen.
- You execute helm Rollback my webserver the installation that needs to be rolled back spaced, which version one is the version in this case, if we have 
  six or seven versions, you mentioned whichever version you want your installation to roll back to hit enter roll back was successful.
- execute Helm history my web server and you will see a new version now. See this version three.
- So it would have use the templates from version one and it has done the installation again. But the version is now three and it says rolled back to 
  one.
- If you execute kubectl get secret kubectl like that kubectl get secret will see multiple version files here, version one version two where the failure 
  occurred and version three when we did a roll back. That is how you can roll back.
- I have already showed you in the previous section when you do a uninstall, if you say helm uninstall my-webserver if you do not include the --keep- 
  history, then the entire history will be gone.
- It will not be able to roll back or get the installations back.
- So you will always if you want to roll back Even after uninstallation, you should include the --keep-history flag enter.
- This will uninstall if you execute helm ls you won't see my web server here.
- But if we execute helm history, my web server, you still see all the installations you can still execute.
- Helm Roll Back Version three my webserver to version three, you will get this version of the Apache Web server on your cluster again. There we go.
- Now, if you clear it up, if you say helm ls, helm ls you see my web server deployed to kubernetes.
- That is how you can use the helm rollback command so always remember if you want to retain the history while uninstalling the application itself for 
  the package itself you need to use --keep-history, otherwise the history will be gone.
- Let me do the normal uninstallation without keeping the history.
- Now, if I try to execute helm history, my web server, there is no more history.
- It says release not found even if i execute 'kubectl get secret'.
- All the secrets for the web server are gone.

***

## Create Namespace
- To install a package within a namespace, I have told you that you will have to create the namespace first and then use the namespace in the 
  installation command.
- Helm install my web server Bitnami/Apache, then --namespace and provide the namespace you would have created, for example, my namespace instead of that 
  you first create the namespace and then use it here, Helm gives you the option or a flag called --create-namespace.
- This will automatically create this namespace for us, and this installation will happen for that namespace or under that namespace. --Create-Namespace 
  is the option.
- The installation this time will be done under that particular namespace if we execute helm ls. You can see that.
- This is the default namespace, so you'll have to say Helm ls --namespace my-namespace and you will see the my web server under that namespace But there 
  is no analogous to this for deletion.
- There is no --delete namespace because we can't be sure who else is using the particular namespace that got created.
- So we will not be able to automatically delete it by using a hyphen hyphen delete namespace when we do uninstallation.

***

## Install or Upgrade
- In this lecture, you learn how to use the helm, upgrade or install command.
- This is how you use it 'helm upgrade --install  My web server bitnami/Apache'.
- Right now, I dont have my web server under my default namespace.
- The way this command works, it will first check if the installation is already there.
- If it is there it will do the upgrade, otherwise it will do a
- Install this is very helpful in our CI CD pipeline as the code gets committed to git or any other repository and the CI CD pipeline gets kicked off for 
  the very first time.
- We want to do the installation, but from that point we want to do a upgrade.
- That is where we can use this helm upgrade or install command. Enter it says release My web server does not exist, so it went ahead with the 
  installation.
- See this here installing it now, let me clear it up run that command again.
- This time it should do a upgrade for us. See that revision two.
- you scroll up, it says my web server has been upgraded.
- So it is a install or upgrade command.

***

## Generate Release Names
- So far when we have done a helm install, we have been providing the name like web server mydb etc.
- Instead of that, we can ask Helm to choose a name for us 'helm install bitnami/Apache --generate-name', this option or flag will generate the name 
  automatically for us.
- The installation will be successful and then you clear it up do a Helm list.
- You see the new installation right here.
- It says Apache and then a random number.
- So it derives the name of the release or installation by using the chart name, which is Apache and then hyphen a random number instead of that.
- If you want to control it a little bit, you can do that.
- You can provide a template, take the previous command, the installation command and at the end,
- when you use a generate-name, you can also use --name-template.
- Here we are stepping into the template engine a little, which you will learn more in the next few section within double quotes You can provide the 
  template within this double quotes I want it to be called as web server. Or my web server hyphen use the expression syntax.
- This is the expression syntax in template ingo templating, and within those double braces we can use functions Rand Alpha A Capital Alpha.
- This will generate random alphabets for us.
- How many I want seven alphabets space. You can use the pipe symbol. Give the output of this to all lower.
- So this is another function.
- So we are using two functions here one function that will generate random alphabets how many Seven.
- Then we are piping the output of it, using the pipe symbol to another function called lower.
- Let's see the output of this hit enter.
- Once the installation completes, successfully clear it up.
- 'Helm ls' Look at the name that got generated right here.
- My web server is the text I had in the template hyphen This is the randomly generated alphanumeric value or just the alphabetical value, and it is all 
  lowercase.
- That is how we have the template here.
- So if we try to use the uppercase, we will have some issues with Kubernetes.
- Let's change that to upper Instead of lower upper will convert everything to uppercase hit enter.
- And we should see some issues there we go, kubernetes when it tries to create the secret names, etc. As you can see here for the version, it is trying 
  to create a secret.
- But the secret name, which is derived from the release name, cannot be uppercase, kubernetes follows some conventions.
- So here it is saying these characters the randomly generated alphabets are uppercase and that is wrong.
- That is the reason we have used lowercase here for the naming.
- So in this lecture, you have learned how to use hyphen hyphen generate name, which will automatically generate a name for you based on the chart name 
  that we are using and a random number at the end Or you can provide a template like this within double quotes.
- you have provided your own value - you have started using some templating functions like RandAlpha and also lower case function.

***

## Wait and Timeout
- When we do a helm install, the helm install command considers the installation to be successful as soon as the manifest is received by the kubernetes 
  API server it doesn't wait for the pods to be up and running if you want that to happen.
- You can use the hyphen hyphen wait option when we use hyphen hyphen wait. It will wait.
- Helm will wait for the services and deployments to be created, and also the pods should be up and running only then the installation is considered 
  successful.
- If not, the installation will be considered as a failure by default.
- It will wait for five minutes, 300 seconds.
- And if the installation doesn't complete, if the pods are not up and running within that five minutes, the installation will be marked as a failure.
- If you want to change the timeout, you can use the hyphen hyphen timeout space.
- Specify the time in minutes five m and 10s.
- This is how we specify the timeout minutes and seconds.
- It is important to understand that sometimes the image pull can take a long time, depending on the network bandwidth, etc. So a failure need not be a 
  real problem in the Kubernetes cluster.
- It could just be the resources and the network bandwidth.
- So when you are using --wait in your CI CD pipelines, it is recommended that you give a long time out maybe 10 minutes or depending on how long you 
  think your Cluster creation might take given the network, latencies, etc. you can use those many number of minutes.

***

## Atomic Install
- When we use the --wait option, if the installation is not complete if the pods are not up and running in the given time-out period, or if you use the 
  default time-out within five minutes, then wait will mark the installation as a failure if you don't want that to happen.
- If you want to go back to the successful previous release so that your cluster will be using the previous deployment, which was successful.
- You can use the --atomic option.
- So --atomic will automatically roll back to a previous successful release.
- If the installation fails within the default time period when you use the --atomic automatically -- wait will be enabled.
- You don't have to use it.
- It will wait for five minutes by default if the pods are not up and running within five minutes.
- Instead of marking the installation as a failure, it will roll back to the previous successful release.
- If you want to control the timeout, you can use -time out and give it more time Seven minutes, whatever seconds.
- That is how you provide the timeout, but --wait will be enabled by default when you use --atomic.
- This is very helpful in CI CD pipelines, where you don't just want to leave it in a failure state, it can roll back to a previous successful release.

***

## Forceful Upgrades
- In this lecture we will learn about some flags which we can use with helm upgrade.
- When we do the helm upgrade kubernetes receive the requests to modify the existing objects.
- It will restart the pods whose values got changed as it is not restarting all the pods all the time.
- But if we have the requirement to restart the pod then we can use the '--force' flag, so it will forcefully start the pod.
- As helm will not modify the pod, instead of modifying it will delete the deployment and then re-create the deployment, as a result kube will delete the   
  old pods and create the new one.
- So there will be the downtime so if you have such requirement then only use this option.

***

# Create Charts

## Create First Chart
- To create the chart we need to use the 'helm create' command with the chart name - 'helm create firstchart'.
- Generally helm using the nginx chart to create the our chart but we can use the different type of starter pack that helm give us on later section.
- We can use the different charts but by default it will use the nginx chart.
- So once you run the command then you can see that there is one folder got created with the name you have given to chart name.
- Go into that folder you can see there are 2 yaml files  Charts and values and 2 folders charts and templates.
  - Charts.yaml     -- It is the file where all the matadata are available about the charts.
  - Chart Folder    -- Right now it is empty but if this charts is depends on any other charts to get its job done, then those charts will be pulled and 
                       stored inside this charts folder. 
  - Template folder -- It is the important folder. Here we have all the templates like that deployment.yaml, Ingress.yaml and Service.yaml that are used 
                       to render the Kubernetes Manifest to package and deploy this project later on to Kubernetes cluster.
  - Values.yaml     -- This guy contains all the values, the default values that should go into the template yaml files, which are under the templates 
                       folder, we can override these values when we install a particular Package, or when we install a particular chart, you know how to 
                       override them providing your own values file or by using the --set option or --values option.


***

## Install Chart
- Now to install the chart you need to run the command 'helm install app_name chart_name'.
- As we discussed it is running on nginx chart by default it will run the nginx on kubernetes pod.
- once you run the command it will give you some information with notes and that notes are coming from the path 'chart_name/templates/NOTES.txt'.
- This is the file using which this is being generated here, and there are certain templates in the file.
- The helm template syntax is used there in the file.
- These will be replaced by whatever values that are there in the values.yaml Or we can override the values here using our own values.yaml during 
  installation or using --set command.
- So dynamically, the values in this NOTES.txt as the installation happens and it finishes, Those values would be used here and will be replaced, and 
  that output after that replacement is what you see after running the command.
- Copy that notes, there are by default 4 commands when chart is installed and since this is the type of nginx chart the service type that is used is  
  cluster IP.
- We can verify this by checking the values.yaml and service.yaml file by default service type is cluster IP, we can change it to nodeport or ingress.
- We will see that in later on, as of now it cluster IP so we can use it inside the cluster only and if we want to use it outside the cluster we need to
  do the port forwarding this is what the instructions are given into the notes.
- Run the commands and the access the URL.

***

## Chart.yaml
- This file has main 3 element 1. apiVersion, 2. Name, and 3. Version, rest of the fields are optional.
- This document is very self explainer as all element got explained with the comment below it.
- The apiVersion decides the rest of document means what structure needs to be followed, rest of the elements are mandatory or optional element we are    
  using that are determined by the apiVesion.
- Helm 3.0 using the apiVesion 2 and in future if this apiVersion got changed then the mendatory and optional elements are also get changed.
- There are few element which you can know are as below:
  - apiVersion: 
       - The apiVersion decides the rest of document means what structure needs to be followed, rest of the elements are mandatory or optional element we 
         are using that are determined by the apiVesion.
  - type: 
       - It can be application or library.
       - Typically, when we use a chart to deploy are to release or to install application, then this type will be application and it will have the 
         templates folder, which will have the different templates that will be used to install our application on a kubernetes cluster. But this can 
         also be library.
       - A library project will have reusable functions that can be used across charts. So when we define a chart as a library project, it will not have 
         any templates and there will be no releases or installations done using that chart. It simply is to define some reusable functions that can be 
         used across other charts, other library charts or other application charts.
  - version:
       - This is the version of the chart, it starts with 0.1.0. You can change this to whatever you want if you want to. You can start from 1.0 as well, 
         and they will bump it up.
       - The minor and major versions will be upgraded as you keep changing your chart when you make changes to values.yaml or when you make a change to 
         Chart.yaml etc. You will be upgrading this version just like how you manage versions for your applications.
  - app version.
       - This is the application that is being packaged through this chart. This is the version of the application that is being packaged using this 
         chart, so you can start with whatever application version you how currently, for every application, whether it is 1.0 or 1.9 or 4.something, 
         depending on the version of your application, you will just mention that application here.
- There are few more element that we can use with this yaml file are:
  - icon: 
       - Icon is the name of the element space provider JPEG or SVG url here. Tools like Kube apps will take this jpg and render it onto that UI.
         this jpg should simply represent your project if you have an icon. You can point it to that icon on the internet.
         ```
         icon: http://www. bharaththippireddy.com/project.jpg
         ```
  - keywords: 
       - keywords a list of keywords that explain what this project does. These are like tags. you can include any number of keywords. This is a yaml 
         list.
         ```
         keywords:
           - db project
           - healthcare
         ```
  - home: 
       - you can define the home URL, this will be the URL of your website.
         ```
         home: http://www. bharaththippireddy.com/
         ```
  - sources: 
       - This is a list of sources. Again, you can have as many number of sources as you want. Here, I'm using the same website. This can point to 
         the url from which the source for your project can be downloaded.
         ```
         sources:
           - http://www. bharaththippireddy.com
           - http://www. bharaththippireddy.com
         ```
  - maintainers: 
       - maintainers who are responsible for maintaining this chart. Again this is the list and it can be an individual name or a team name or a company 
         name etc. And also we can provide an email with the name so if can be as follow
         ```
         maintainers:
           - name: chirag
             email: test@gmail.com
           - name: TeamA
             email: teamA@gmail.com
         ```
- So these are all the optional fields, which if you see, don't be surprised and as I suggested please go through the comments that are there for most of 
  these elements to understand these in even more, at even more deeper level.

***

## Templates
- Template folder is the heart of every helm chart.
- It has the templates of yaml files using which the Kubernetes manifest will be generated and when those manifest are sent to kubernetes. It will create 
  all the kubernetes resources for our application.
- Now when we create the chart it will create the template folder and in that folder there are 4 yaml files are there so we will discuss on that.
- All these files are responsible for generating the final manifest that will be sent to Kubernetes.
  1. deployment.yaml:
       - This file is looks like the deployment file which we use directly to create kubernetes deployment.
          ![img1](https://github.com/007chiragshah/Helm-Chart/assets/131476637/3cc3c45f-559d-47d2-9c62-762fdace62f9)
       - See this API version kind metadata. It has a name, labels, spec replicas, etc. But the key here it has placeholder see this templates.
       - This is the Google Go templating syntax. An entire section is dedicated to this where you will master.
  2. hpa.yaml:
       - Again, this looks just like a file that we use to create horizontal pod auto scalar type of resource on Kubernetes, but it has conditional 
         logic at top in file.
       - You see if just like any other programming language, you will learn in detail and you will use conditional statements in the next section again. 
  3. ingress.yaml:
       - This ingress dot yaml is responsible for configuring ingress service type for our application.
       - Again, it is conditionally turned on.
       - As you can see up top here, it looks for a value in the values.yaml and If that is true, only then ingress will be enabled.
  4. service.yaml:
       - It looks just like a service yaml, but it has various place holders. So depending on the values you have in your values.yaml file, you can use
         different service types for your application.
       - You can configure different service types for your application.
  5. serviceaccount.yaml:
       - It creates the service account through which all the work is done for your application.
- If you want, you can delete some of these templates.
- These were generated when you created the chart, but if you think you are, project doesn't need a service account, you can just get rid of this yaml 
  file.
- If you think your project doesn't need a ingress configuration, get rid of that yaml file so you can freely delete, modify, add.
- If you need some other type of resource here, pod.yaml file, etc. you can just add it here and automatically Helm will take that template, generate a 
  manifest and send it to kubernetes, That's the beauty of Helm.

***

## _helpers.tpl file
- Here .tpl stands for template.
- It uses the underscore at the beginning so that it'll always come up top, when we sort the files in this directory. And as the name itself says it is, 
  helpers file.
- While all the other yaml files in this folder are used to generate Kubernetes manifest, which will eventually be used to create Kubernetes resources.
- This .tpl will not generate any Kubernetes manifest, It will simply have some methods that will be used in all these files here.
- So any template methods we want to reuse across these templates can be put into this template file.
- You can see in that file the function there is a bunch of functions are defined.
  ```
  {{ -define "firstchart.name"}}
  ```
- define keyword is used to define the function in templating language (Google go templating syntax)
   ![helpers](https://github.com/007chiragshah/Helm-Chart/assets/131476637/aec50c6c-f657-4400-ae2f-052a2862317b)
- Within this function the logic and methods are defined and So within this, whatever it returns, will be used wherever we are invoking this function and 
  to include this template method in our template files, go to the deployment.yaml under the metadata for name instead of hard coding a name It is using 
  this first chart dot full name.
  ![helpers_1](https://github.com/007chiragshah/Helm-Chart/assets/131476637/8beca2fd-3a31-477d-9e52-e5ca462c96bf)
- It is invoking this method by using the include include is the other method in the templating syntax.
- This is responsible for including this method defined in the helpers .tpl, and this '.' points to all the data that our template receives.
- We will learn more about '.' when you work with Values.yaml in the next few lectures.
- So this '.' is being passed as a parameter So there are two parameters they are given to this include the method to invoke and the data that should
  be passed to that method.
  ```
  include - function
  firstchart.fullname - parameter
  . - includes all the method
  ```
- And similarly, under labels, you see, we include another method firstchart.labels, if you go to the .tpl, you can find that as well.
- That's the method that is being invoked, this guy is responsible for returning labels following the kubernetes naming conventions for labels so you can 
   even define your own templating methods once you learn the syntax here and you can reuse those methods across the yaml files.

***

## Values.yaml
- As you already know by now, will have the default values that will be used across the template files under the templates directory.
- So the user need not provide all the values when he doesn't provide a value. These default values will be used and he can always override these 
  defaults by providing --values, option view his own values.yaml, or by using the --set flag when he does a installation or release.
- There are few element we will discuss are as below:
  - replica count:
      - If you copy this replica count, go to the deployment.yaml , and search for replica, you see under spec. This value determines the number of 
         replicas that should be created.
  - Image:
      - It determines which image should be pulled to launch the containers within the pods.
      - In this case, it is nginix, and it also has a pull policy which can be, if not present, always etc. if not present, meaning if the image is not 
        already cached on the Kubernetes cluster but was never pulled only then go ahead Pull that image. If the cached image is already available, then 
        go ahead and use it. If you use the always option, the image will be always pulled for us,
  - tag:
      - Here determines the tag that should be used when the image is being pulled.
  - service account:
      - It is enabled by default. As you can see, create is true say a service account will be created for this chart.
        ![service_account](https://github.com/007chiragshah/Helm-Chart/assets/131476637/1a9c293f-5ec2-4137-9e23-b1327d316b3f)
      - When we do a installation for every installation, there will be a service account that will be created. if you turn it to false that will not be 
        created.   
        ![service_account_1](https://github.com/007chiragshah/Helm-Chart/assets/131476637/035c784b-9970-40ac-a1e0-8cb6875c6cb3)
      - You can go to the serviceaccount.yaml file under your templates. Here, see this flag up top (in image), Only if this property is enabled, it is 
        true Only then a service account will be created that will become a part of the manifest. 
- Keep scrolling down in values.yaml file, we have the pod annotations, pod security context, then the security context.
- The beauty of values.yaml is It gives you a lot of default values which are commented out when a value is commented out it will not be used. You can 
  always uncomment it and provide a value of you're own.  
  - services:
      - It determines how our pods are exposed out. By default, it uses cluster IP but You can use Nodeport very easily. You can change this to Nodeport, 
        and you can also configure ingress if you want to configure ingress, You need to have a ingress controller up and running on your Kubernetes 
        cluster.
  - resources: 
        ![resources](https://github.com/007chiragshah/Helm-Chart/assets/131476637/02d3ef43-68fd-4670-90e0-cc142db95abd)
      - As you can see, there is a lot of documentation available and also the default values it is recommended, as you can see from the documentation 
        here in above image.
      - They recommend not to give default values because we never know in which environment the installation happens, how much capacity it has So it's 
        better We leave this to the deployment team or the DevOps engineer to determine the CPU, the memory that is that should be allocated for our pods 
        and resources.
  - auto scaling:
      -  It is by default disabled. You can always enable auto scaling, provided the minimum replicas, maximum replicas, target CPU utilization
         and so on.
  - Last and a little advanced is the node selector tolerations affinity, which are used by very few projects. But you can use these to pick the nodes in 
    the Kubernetes cluster, where your pods can run. So if you have such a requirement, you can configure all that from those three sections.

***

## Helm Package:
- In this lecture, you will learn how to package your chart so that it can be distributed or shared through repositories.
- It can be used to install the software across environments, testing, staging production through our CI/CD pipelines as well.
- We will learn how to share different versions of a chart using chart repos in a section later on.
- To package a chart Execute the command 'Helm package chart_name', which is firstchart in our case.
- after execution you can see that one zip folder is created with name 'chart_name-version.tgz' which is 'firstchart-0.1.0.tgz' in our case.
- So this information name and version, it takes it from this chart.yaml from the metadata it uses the chart name that is there inside this chart.yaml.
- So it tars this complete firstchart directory and then it uses the g zip utility to zip the directory.
- helm Install Command can work with this packaged version  the targz zip it knows how to untar it, unzip it and do the installation for us and helm 
  install, expects the naming convention like this to be followed. That is the 'chart_name-version'.
- we can also pass additional flags here.
- Helm Package First Chart You can use -dependencies-update, or The shortcut for this you can use -u.
  ```
  helm package firstchart --dependecies-update
  or
  helm package firstchart -u
  ```
- This will pull the latest dependencies, If this chart depends on other charts, it will pull the latest versions of all those charts puts them
  under this charts folder before the packaging is done, and then the packaging will be done.
- Those charts will become a part of the package and will be used during the installation.
- Next, you can also use -d option if you don't want the chart to go into the current directory then If you want this package to go into a different you 
  use -d or --destination and then provide the path where you want to copy that package to.
  ```
  helm package firstchart -d path_to_save
  or
  helm package firstchart --destination  path_to_save
  ```
- There are several other flags which you can read through.
- Also, you'll be learning some flags that can be used for signing and securing the charts or the package in sections later on.

***

## helm ignore
- The .helmignore file is used to specify files you don't want to include in your helm chart.
- If this file exists, the helm package command will ignore all the files that match the pattern specified in the .helmignore file while packaging your 
  application.
- This can help in avoiding unnecessary or sensitive files or directories from being added in your helm chart.
- The .helmignore file supports Unix shell glob matching, relative path matching, and negation (prefixed with !). Only one pattern per line is 
  considered.
- Here is an example .helmignore file:
```
# comment

# Match any file or path named .helmignore
.helmignore

# Match any file or path named .git
.git

# Match any text file
*.txt

# Match only directories named mydir
mydir/

# Match only text files in the top-level directory
/*.txt

# Match only the file foo.txt in the top-level directory
/foo.txt

# Match any file named ab.txt, ac.txt, or ad.txt
a[b-d].txt

# Match any file under subdir matching temp*
*/temp*

*/*/temp*
temp?
```
- Some notable differences from .gitignore:
  - The '**' syntax is not supported.
  - The globbing library is Go's 'filepath.Match', not fnmatch(3)
  - Trailing spaces are always ignored (there is no supported escape sequence)
  - There is no support for '!' as a special leading sequence.
  - It does not exclude itself by default, you have to add an explicit entry for .helmignore

***

## helm lint
- Another useful Helm Command is the Helm Lint Command, the Helm Lint Command will scan through all the template files and the values.yaml files for our 
  chart and it checks if there are any issues weather that there it is Syntactical issues are indentation issues in the yaml files to use it, use the 
  command 'helm lint chart_name'. 
```
helm lint firstchart
```
- Execute the command and it says linting first chart and it uses three levels of details info, warning, and error.
![helm lint](https://github.com/007chiragshah/Helm-Chart/assets/131476637/365c10ff-2abb-4978-993d-b3ab0405c2ea)
- Here you can see this info in chart.yaml icon is recommended.
- It's not an issue, It's not an error, It's not a warning, It's just a info.
- If you have a icon, then it will look good on a UI tool, That's why it is recommending a Icon in our chart.yaml.
- info and warning will return a zero  exit code so if helm is being used in your Jenkins or in any other process That process can see by running the 
  helm lint and If it is a zero exit code, it is OK it is just info or warning But if it is an error, this Helm Lint will return a non-zero exit code so 
  you can make a decision based on what the helm lint returns when you use Helm lint in other processes.
- Now we will generate an error and will check this with 'helm lint' command.
- Now to generate an error go to one of these template files and You can start with the deployment.yaml, take out one of the braces from the template 
  syntax anywhere and save the file.
- Now do the 'helm lint' again, and you will immediately see that it says there is an error.
![helm_error](https://github.com/007chiragshah/Helm-Chart/assets/131476637/c133fd39-259a-4649-a315-9608854561a6)
- This time it's not just info or warning, it's error, and it says error converting yaml to Json. So when it is trying to render it, there is a 
  syntactical problem.
- Now fix the issue and check the 'helm lint' again and this time i won't give any error.
- Similarly, even if the indentation is wrong, for example, if we remove intendant space from deployment.yaml file and save the file.
- Let's see what happens do that lint again and It says that is a issue with that. This time it is indentation. It gives you where exactly that issue is 
  happening. So you go back fix that issue and execute the lint again. Now No more issues.
- So you can use this to validate your template files, the syntax of the value.yaml, etc. With in your chart, this command can take multiple charts at a 
  time so If you have second chart, you can give that as well and It will lint that chart too.
- And also, if you have the tar dot g zip file, it can go against that zip version as well.

***

# Templates deep dive

## Templates Action
- One of the basic and most used Helm templating syntax or elements is actions, Actions start with two Curley brackets '{{' and also end with two Curley 
  brackets '}}'.
- Within these actions, we can use several other elements from the helm templating syntax, such as defining variables, using conditional logic 'if', 
  using loops, invoking functions, and all of that just like any other programming language.
- So in our template files, anything outside of these action elements, what you see here up top will be rendered as it is in the output.
- This labels the spec, the replicas, etc. All these will be rendered as it is, but whatever you have inside these action elements, they will be 
  evaluated dynamically.
- So here you can write all the logic you want using the helm templating syntax, conditional statements, looping statements, variables, invoking 
  functions, which will be learning in the next few lectures.
  ![helm action](https://github.com/007chiragshah/Helm-Chart/assets/131476637/146618d0-39d4-475c-9bf6-67302bf291b0)
- As you can see i have added one action below the kind with Curley brackets.
- As you can see here, all these guys have a hyphen '-' at the beginning. Most of them have a hyphen.
- This hyphen is to remove any trailing or leading white spaces. So, yaml is very strict when it comes to indentation so to avoid any errors, we use 
  hyphen so that there are no unnecessary leading or trailing spaces.
- So we have kept the space in our action and then save the file.
- We use the command 'Helm Template First Chart', so we are not doing a install or upgrade, I just want to see how the output will be, how the manifest 
  will be generated.
 ![helm action op](https://github.com/007chiragshah/Helm-Chart/assets/131476637/e37134ba-4a39-4e3f-a604-c9d56fd6214c)
- Now see the output all the space is removed and That is the reason they have hyphen everywhere, wherever they are rendering something or using these
  actions, they will have this hyphen to remove unnecessary spaces, which can cause yaml indentation issues.
- So simply remember, these action elements are where we define the dynamic logic within which will be using various other Helm templating, syntactical 
  elements and anything outside of these actions, as you can see, metadata, etc. will be rendered as it is in the output and that will be sent to 
  Kubernetes.

***

## Template information
- When Helm renders a template, it passes all the information for the template as a single object represented by DOT '.'
- If you open the deployment.yaml, hpa.yaml or ingres.yaml you will find this dot at the beginning and then values.
![templates](https://github.com/007chiragshah/Helm-Chart/assets/131476637/5be05bf7-3026-4c1a-ae0c-85580627e8ac)
- So this dot represents all the information that a template can use, and it has sub-objects like values. The sub object values contains all the 
  information from values.yaml
- So here in the deployment.yamlL under spec, you see a if statement does syntax of which you will learn in lectures later on, It is using 
  '.values.autoscaling.enabled .
- If you go to values.yaml and search for auto scaling, see that auto scaling as seen in below image.
![values](https://github.com/007chiragshah/Helm-Chart/assets/131476637/2e996c5b-e43a-41bb-99af-ff414b31c78e)
- It has a sub element called Enable. That is the value that is being used right here.
- So the .values is a sub object values is the sub object of the '.' object and it has all the values from the values.yaml.
- You can add your own custom values here as well.
- Next, the DOT also has several other subjects, if you want to access the chat information in one of your templates, you can do that using the Dot.chart 
  object.
- for example, {{.Chart.name}} or {{Chart.version}} or {{Chart.appVersion}} etc.
- Next is the .release object, so '.' Route Object has a sub object called Release, This will give us the release information when we run a release, 
  whether it is the installation, whether it is an upgrade and so on.
- So release you can use for example {{release.Name}} or {{release.Namespace}} or {{release.IsInstall}} or {{release.IsUpgrade}} to retrive the name or 
  namespace can be retrieved Whether it is the installation or upgrade can be retrieved is install will tell us a boolean true or false.
  ![releae](https://github.com/007chiragshah/Helm-Chart/assets/131476637/9c087938-3f41-4ad2-998f-008b18d4dafc)
- If it is installed, you can make a decision or If it is upgrade, you can make another decision.
- So is Upgrade tells you whether the release is upgrade, Then finally, you can also get the service and save the file.
  ![release_op](https://github.com/007chiragshah/Helm-Chart/assets/131476637/17e64176-dc97-451e-a6b9-3efe209c584c)
- Now again run the 'helm template' command with chart to check the output and we are getting all the details except release name as you can see in the 
  above image, it is because we are generating the template here when you do a real release.
- It considers the template as a installation that is the reason release.IsInstall is true. Release.IsUpgrade is false.
- The last one is Template, you can get the information of the current template that is being rendered, it is as {{.Template.Name}} and 
  {{.Template.BasePath}}.
- Now save the file and re-run the 'helm template' command, And you see the information of the chart, which is the name, it has a complete path of the 
  template 'firstchart/template/deployment.yaml' and If you want just the base path , you get just the base path, which is 'firstchart/template'.
- So this is the foundation and very important.
- Remember, Dot '.' represents a object that has the entire information that can be accessed in any of the templates. .Values is a sub object that points 
  to values.yaml, .Chart points to Chart.yaml, .Release will give you the release information dynamically any installation or upgrades happening and 
  .Template will give the information about the current template that is being rendered.

***

## Pipe lines (|)
- Go to the Deployment.yaml go to the metadata section under labels, you will find this pipe symbol. Not only there you will find it in several places in 
  the deployment.yml and other template files as well.
  ![pipelines](https://github.com/007chiragshah/Helm-Chart/assets/131476637/80f993d0-41cf-41c1-8b59-3d51491f1642)
- So this pipe or pipeline allows us to chain multiple expressions, commands or function calls.
- The output of function on the left side of this pipe will be passed as an input to the function or expression on the right hand side.
- If you are familiar with the Unix command line, You know what a pipe is. The output of one command is passed as input to the next command.
- Now we add one action in our deployment file which is as below:
  ```
  {{.Values.my.custom.data | default "mycustomtest" | upper | quote}}
  ```
- Here we're taking the value from values.yaml file which we have added earlier and it's value is "test". 
- Then we are using next function with '|' which is default and its available in templates with value "mycustomtest" so if helm did not find the value 
  from values.yaml it will apply default function's value and then we are using next function which is "upper" is used to convert text in upper case and 
  last is "quote" function to apply the quotes to the value.
- Now save the file and re-run the "helm template" command and check the o/p it will print "TEST" as we have this value in values.yaml file and it's 
  quoted and in upper case due to other functions which is "upper" and "quote".
- Now you can check the same by removing the value from the values.yaml file and you will get the output as "MYCUSTOMTEST".

***

## Functions
- Helm gives us various template functions that can be used to transform the data within our template.
- You've already seen some functions like default upper , quote, etc..
- If you scroll down in the deployment.yaml you will see various other functions like and nindent the n indents stands for new line indent, indentation 
  is very important in YAML files.
  ![function](https://github.com/007chiragshah/Helm-Chart/assets/131476637/1a81d87d-92fc-436c-b344-b6fbf9a5a774)
- If the indentation is wrong, you will get errors when the templates are generated and when we do the installation.
- So any n indent adds a new line and also adds as many number of spaces as we provide as an argument to this function.
- In this case, this four is the argument we are passing to this n indent function. So it will add four spaces along with the new line when it renders 
   what our data is being passed in through this pipe the output of whatever we have on the left will be given to this n indent function and it will add 
   a new line and the required indentation of four spaces and here under match labels you see and indent again, Here we are adding six spaces along with 
   that new line.
- Next there is a function called 'toYaml' is used to covert the data into yaml, see when we get the data from the values file, chart file, etc. we get 
  it as an object, so this 'toYaml' function convert current object to yaml and push it to o/p as yaml.
- You will see various other functions as you visit various templates and learn if else conditions looping in the next few lectures.
- To know all the functions that are available visit the site - 'https://helm.sh/docs/chart_template_guide/function_list/'.

***

## Use Conditional logic
- Now  In this lecture, you will learn how to use conditional logic in the Helm template files.
- To do that, go to the values.yaml and define element of your own, for example as below:
  ```
  my:
    flag: true
  ```
- So the bullion fields in YAML carry values true or false, If you go to the service account section, in your values.yaml You will see that it has a 
  field called create, which is true. Similarly, if you do a search and go to ingress section, you see enabled is false.
- So on these values, we perform a conditional check in our template files, go to the deployment.yaml right after the second element, which is kind.
  write the function as below:
  ```
  {{- if Values.my.flag }}
  {{"Output of if" | nindent 4}}    --- Here you can write any statement or logic you want to run if the condition is satisfied
  {{- end}}   ---To close the if statement
  ```
- This, if is very similar to many programming languages, where it will check if the given file value is true. If it is true value, or expression if it 
  is true, then whatever we put in between, that will be a part of the output and the if ends with {{- end}}.
- Now save the file and execute 'helm template firstchart', and you can see the output which we have and this is because the flag we kept true.
- Now go into the values.yaml and change the flag from true to false and check the output it will not come.
- We can also use the if-else block as per the other programing language, we write that block as below:
    ```
  {{- if Values.my.flag }}
  {{"Output of if" | nindent 4}}    --- Here you can write any statement or logic you want to run if the condition is satisfied
  {{- else}}
  {{"Output of else" | nindent 4}}
  {{- end}}   ---To close the if statement
  ```
- Now as we have already make the flag value false so when you execute the 'helm template firstchart' command it will print the output of the else block.
- Let's see where if is used in deployment.yaml and check the purpose of using the if statement, first we can see that it is used to check with not '!'
  ```
  {{- if not .Values.autoscaling.enabled }}
  replicas: ---- 
  ```
  operator, means if the autoscaling is not enabled in values.yaml file then the replicas count should be applied and if autoscaling is enabled then 
  replicas count will not be applied and you can check in  hpa.yaml there is also mentioned at top if autoscaling is enabled then it will create the 
  scaling.
- There are other sections where if is used, in metrics section if is used to check the cpu utilization, in ingress section is used to check it is 
  enabled or not etc.
- Now there is one thing that we can use the more than one or two expression or values with if as you can see in the below image.
  ![ifstatement](https://github.com/007chiragshah/Helm-Chart/assets/131476637/fc1ade7f-3e70-4234-b7f4-2d4f7f600cb2) 
- Here we are using 'and' this should be true And also this entire thing in brackets should be true. Only then the if statement will evaluate to true.
- And you can also use 'or' instead of 'and' by using the 'or'.

***

## Use With
- For this go into the depoyment.yaml file and define one new element with previous one which we done earlier as below:
  ```
  my:
   flag: true
   values:
     - uk
     - usa
     - india
     - russia
  ```
- Here till flag is already we have defined earlier and now we have added the values in list format.
- Now go into the deployment file and add the action to use the 'with' block as below:
  ```
  {{- with .Values.my.values }}
  {{- toYaml . | nindent 2 }}
  {{- end }}
  ```
- So here you can see that the 'with' block is quite similar to if statement in terms of syntax as 'with' block is also closed with {{- end }}.
- But here we have used the 'toYaml' function, it is because what the values we will get from '.Values.my.values' is as object so to convert it into yaml 
  we have used this function.
- Also take a note that the '.' we have used with 'toYaml' function and '.' which used before 'Values' both has the different scope of work, means the 
  '.' we have used with '.Values' is indicates the root object means it has all the information from the values.yaml file and the '.' we have used with 
  'toYaml' has the information of only current object which comes from the values which we defined as a list in the values.yaml file.
- To make that '.' which is with 'toYaml' function as a root object we need to use the special symbol which is '$' with '.' which is as '$.'
- Now save the file and run the 'helm template firstchart' command to check the manifest and you can see that it is printing the list which we have given 
  into values.yaml file.
- Now as we are using the 'else' statement with 'if' same we can use it with 'with' block and the syntax would be as below:
  ```
  {{- with .Values.my.values }}
  {{- toYaml . | nindent 2 }}
  {{- else }}
  {{"Output of the else" | nindent 2 }}
  {{- end }}  
  ```
- Now to check this first need to make list empty from the values.yaml file as below:
  ```
  my:
   flag: true
   values: []
  ```
- Save the file and now run the command 'helm template firstchart' and you can see it will execute the 'else' statement.

***

## Define Varible
- We can define the variable in yaml file with $Var_name as below with action
  ```
  {{ $myFLAG = true }}
  or
  {{ $myFLAG := .Values.my.flag }}
  ```
- You can use camel keys or Google Go uses the second letter in all capital. This is the convention Google Go uses when there are two words in a variable 
  name to assign a value, you can assign it whatever value you want if it is Boolean you assign true or false and If you want to assign it string type, 
  you can assign as "test".
- Once you assign a particular type to a variable, that variable will become of that type, If you try to assign different values to this variable later 
  on in the template, those will just be ignored, They will not be used and The initial value will be used.
- Let mw explain you with an example, So initially we are assigning the Boolean type to the variable means true or false, then if we assign the string 
  type then that will be ignored and it will use only boolean which was assigned initially.
  ```
  {{ $myFLAG = true }}
  {{ $myFLAG = "test" }}

  {{ $myFLAG }}

  o/p = true
  ```
- So that is how you can define and use variables within your Helm template. You can pass these variables to functions, etc.

***

## Use Loops
- In helm we are using the 'range' for loops as it will print the one value at a time from the list of values from values.yaml file.
- Below is the syntax how the loop works:
  ```
  {{- range .Values.my.values }}
    - {{. | upper | quote}}
  {{- end }}
  ```
- Here you can see we have given the values list which we have written in values.yaml file so from that list it will print one at a time and also note 
  that we are not using 'toYaml' function as it will print the one value at a time from the list instead of whole list.
- Also the scope of the '.' we have used here is different it indicates the the current value of the object and we can use the different other function 
  with that value with '|' as you see we have used 'upper' and 'quote'.
- Now save the file and run the command 'helm template firstchart', you can see the output of this as below:
  ```
    - "UK"
    - "INDIA"
    - "RUSSIA"
  ```

***

## Loop Dict Types
- Range can be used to look through a dictionary of values as well.
- So you can define a dictionary in values.yaml file and then use range to look through it Or if you look at other elements, for example, image it has a 
  set of key value pairs so These can be looked at as a dictionary of values.
- Now let's display all those values.
- To do this go into the deployment.yaml file and we can use range for dictionary as below:
  ```
  {{- range $key, $value := .Values.Image }}
    - {{$key}}: {{$value | quote}}
  {{- end }}
  ```
- So for Dict we need to use two variables one for key and other for the value and then we are assigning the data from image element so key will be 
  assigned to $key variable and values will be assigned to $value variable.
- Then while printing the output you can see that we can use the other functions with value like quote, upper etc. and this block is closed with       
  {{- end}}.
- Now save the file and run the command 'helm template firstchart' to check the output.

***

## Debugging the Templates
- We are already aware of the dry-run and template command in helm, now we will see those commands in debug.
- First we will run the command with the file as it is and commands are as below:
  ```
  helm template firstchart
  helm install myapp firstchart --dry-run
  ```
- Both will give the output without any error.
- Now remove one braces '}' from deployment.yaml file from anywhere and save the file and run both of the commands again and both will gives you an 
  error which is as shown in the below image.

  ![parse_error](https://github.com/007chiragshah/Helm-Chart/assets/131476637/77bd498a-db7d-4493-9cce-8704fcf31f6c)

- Now we seen that both are giving the same error for the syntactical error with the info like what is missing and what is the line number, now remove 
  one of the schema element from the document.yaml file like kind, apiVersion, spec etc and save the file.

  ![schema_validation](https://github.com/007chiragshah/Helm-Chart/assets/131476637/42edbeb7-6558-4af6-afa3-5fa62eda2530)

- As you can see in the above image that --dry-run giving us the error of validation and also saying that which schema element is missing while on the 
  other hand template is not giving us the error and it is generating the manifest which don't have kind element in that.
- That is the difference between a --dry-run and a template command the --dry-run will communicate with Kubernetes, and it knows how to validate the 
  schema here.
- From this we can conclude that the template is only do the syntactical error and not doing the schema validation and on the other hand --dry-run is 
  useful for the syntactical error as well as for the schema validation.
- So templates are good to see what kind of templates are generated and also syntactical issues. But remember, it doesn't do the validation against the 
  kubernetes schema for different types of objects, not only deployment dot yaml, you can play around with ingress service yaml etc. 

***

## helm get manifest
- In this lecture we will learn about the command 'helm get manifest chart_name/installation_name'.
- This command is useful to get the manifest which is used during the installation or upgradation.
- So if the current configuration on the kubernetes cluster is changed by using kubectl command or any other way by using service mesh etc then this 
  command is helpful for comparing both the file.
- The manifest which used during the installation you will get by this command and it will give the manifest for all like, service, deployment etc. and 
  current manifest you can get by using -o yaml with kubectl command and then you can able to compare both the file.

***

## _helpers.tpl again
- This and the next lecture, we will revisit the helpers .tpl file.
- .tpl stands for template because this file hosts several templates that can be used across our template files.

  ![_helpers](https://github.com/007chiragshah/Helm-Chart/assets/131476637/d1de56c0-3392-48fe-b2e7-8ec65da81902)

- The very first template that is defined here is 'firstchart.name' every template.
- You see starts with a comment here in this action element. The /* and */ represents comment like in many other programming languages, and it explains 
  what this template does.
- A template is like a function in programming languages, We can reuse this code here across our template files, and it can be reused within this dot tpl
  file as well and this comment explains what this does to a DevOps engineer or developer.
- A template begins with the defined keyword within the action block, followed by the name of the template within this "", Whatever you see here is the 
  name of the template firstchart.name.
- from firstchart.name, the firstchart is the unique namespace and the name is the actual name of the template.
- Why do we need a namespace?, Because so far, the charts we have been creating or application charts to deploy our applications to Kubernetes. But Helm 
  also supports library charts, Those charts are not specific to any application and also We can reuse those charts across the charts for our 
  applications.
- In that case, we don't want multiple people naming these templates, giving their templates the same name, and then we having problems to use those 
  templates in our application. For example, if a guy has a template called loadonDeployment. This is a template somebody has created and they have given 
  it out as a library chart library.
- Now we start using this template across our template files and another library also has used the same template name, and we are using both the 
  libraries now in our template files, we don't want to have issues with using the same name, that is way the concept of namespace exists, name spaces 
  are like name spaces in .net and packages in Java and modules in Python.
- The uniquely identify a particular function so that we can reuse the same function name across modules, across packages, across projects and so on.
  So namespace is important.
- When we use Helm Library charts, they'll uniquely identify a particular template, and within this define and end blocks We define the entire logic
  where you can write whatever logic you want.
- In this case, it is simply defaulting to the chart name.
- The firstchart.name will return the chart name if there is no value in the values.yaml file for this field called nameoverride.
- If you provide a element called name over ride in the values dot yaml and provide a value that will be used. Otherwise, the chart name will be returned 
  and rendered in the template.
- The comments section will not be rendered in the template, only the logic you put here that will be rendered.
- Next, The trunk function is invoked to truncate this name to 63 characters.

  ![trunc](https://github.com/007chiragshah/Helm-Chart/assets/131476637/2726d698-9dbb-4ac8-86c2-5a0f43e40c80)

- The reason you can read In the comment here, we truncated it to a 63 characters because some Kubernetes name fields are limited to 63 characters.
- Now You can search for this firstchart.name within this template file, that template up top is being used in another template.

  ![template_name](https://github.com/007chiragshah/Helm-Chart/assets/131476637/11c846b9-2d90-442f-963a-32faf9de7d0a)

- See this In the firstchart.selectorLabels template the firstchart.name template is being invoked are used.
- How do we use it, using the include function.
- There are two ways to invoke the template is include and other is template but there is the difference is with template we cannot use the pipeline to 
  use the other functions which we cab able to do with the include.
- Select the firstchart.selectorLabels and search this in the deployment.yaml file and you can see it is used at serveral places spec section, template 
  section etc.
- So there are various templates that do the work for us, and they can be reused across the template files as required, and you can create your own 
  templates as well, which you will see in the next lecture.

***

## Create own template
- In this lecture, you will learn how to define your own templates and use them to do that Go to the _helpers.tpl file copy any of the existing 
  templates. Paste it right on top.
- You can give it a comment. Whatever you want, you can say my custom template.
  ```
  {{/* My custom template */}}
  {{- define firstchart.mytemplate -}}
  {{- .Values.myvalue}}
  {{- end }}
  ```
- This will be helpful for other DevOps engineers and developers.
- A template definition starts with define and a namespace for the template, which is firstchart in this case, which makes it unique.
- .name, I want to call it mytemplate so it will 'firstchart.mytemplate' and it ends with a {{-end}} block within these two.
- You can define your own custom logic in between 'define' and 'end'.
- Our logic here is very simple will simply include a value from the values.file, as defines in the above syntax.
- Now we need to add the myvalue in the values.yaml file at the end as shown below
  ```
  myvalue: test
  ```
- Once it done go into the deployment.yaml file and need to add the action below kind element for this template as shown below 
  ```
  {{template "firstchart.mytemplate .}}
  ```
- Here you can use the include function too and the difference is already discussed, now save the file and run the command 'helm template firstchart'.
  
  ![template_op](https://github.com/007chiragshah/Helm-Chart/assets/131476637/268143cc-0880-4ad7-852e-bfe5dff308de)

- You can see we got the value "test" in output so our template is working as expected.
- Now we can add the default value also in our logic in our custom template so if the value is not mentioned in the values.yaml it will print the default 
  value, so for that syntax is as below:
  ```
  {{/* My custom template */}}
  {{- define firstchart.mytemplate -}}
  {{- default .Chart.name .Values.myvalue}}
  {{- end }}
  ```
- Here '.Chart.name' is the default value we are using so you can also test this by removing the 'myvalue' from the value.yaml.
  
  ![template_op_default](https://github.com/007chiragshah/Helm-Chart/assets/131476637/0ef7eb82-437e-480a-aead-93e46bff54fc)

***

# Advanced Chart
## Add Dependecies
- In Helm if we have dependency to other chart for example mysql so manual first we need to install that mysql and then we can install our web app.
- So in Helm we can add the dependency to our chart and it will be also get packaged in our package, then while installing our web application helm will 
  install both 'mysql' and our 'webapp'.
- Now to add the dependency go to the chart.yaml file and add the dependency as below:
  ```
  dependencies:
     - name: mysql
       version: "8.8.6"
       repository: "http://charts.bitnami.com/bitnami"
  ```
- Here in repository if you have already added the repo so you can directly give the name or give the full URL as given.
- That's it, Now save the file.
- Run the command 'helm dependency update firstchart', it will install the dependency which we have mentioned in the chart.yaml file.
- Once it done you can check into the chart folder there will tar file available for sql.
- Now install the app with command 'helm install my-app firstchart' it will install our web-application.
- Now if you run the command 'kubectl get pods' command then you can see along with the application sql also got installed and you can check the services 
  too.
- So we haven't installed sql manually but it got installed as we have added the dependency in the chart.yaml file.

***

## Using Version Range
- Here we have mentioned the exact version of our dependency but helm is giving the facility to give the range in the version.
- We can use the different operators like >, <, =, >=, <=, and. or to give the range for the version, see some examples below
```
version: "> 8.8.6"
version: ">= 8.8.6 and <= 9.0.0"
```
- The range can be use when we are confident that the newer/higher version will be supported to our application so we can put the range so in the future 
  installation it will install the newer or latest version.
- There are 2 special symbols which is '^' and '~', which we can use for version for shortcut, as you can see in below table

  - ^ charact:
 
     ![syntax_table](https://github.com/007chiragshah/Helm-Chart/assets/131476637/3f08f83c-ff6d-4ab0-9d53-624d91fce039)

         1. ^1.3.4: If the first digit is greater than zero, It will go with the major versions, the max range here is 1.3.4 and it will check the range 
                    between 1.3.4 to 2.0.0 and latest will be pulled.
         2. ^1.3.x: if you used the place holder like x it will work like the next major version is 1.3.0 and it will search between range 1.3.0 to 2.0.0
         3. ^2.x  : it you use the 2.x then it will treat the same and search the range >2.0.0 to <3.
         4. ^0.2.4: if the first digit is less then 1 then it will work with the minor version and here current major minor version is 0.2.4 so it will 
                    search the range between 0.2.4 to next major minor version which is 0.3.0
         5. ^0    : If you specified the 0 then it will be search the range >0.0.0 to next major version 1.0.0
  - ~ Tilde:
      - Tilde symbol is always works with the minor version. it is used for patching if there are minor versions being released as the patching happens.

      ![Screenshot 2024-04-12 124730](https://github.com/007chiragshah/Helm-Chart/assets/131476637/1455fcfb-7a4d-46cd-8d01-e92e89e86670)

         1. ~1.3.4: It will not go for the next major version but it will go max minor version which is 1.4.0
         2. ~2    : If you give only without any minor version it will go for the next major version which is 3.
         3. ~2.3  : If you provide minor version then it will go for the next minor version which is 2.4

- Also, when you do the helm update dependency, this is when helm will pull the dependency. Based on the version You provide in your version file or 
  chart.yaml file.
- Helm also generates a lock file for you, This is similar to any other packaging manager like Node and npm etc.
- If you check the lock file you will see the exact version here which helm pulled off from the given range and it will be latest version.
- chart.lock file will be used across the environment for example if you run this file on the test environment it will pulled the exact version which is 
  mentioned in the chart.lock file.

***

## Using Repo name
- When we define a dependency, we provide the repository url as follows instead of this, as I have already mentioned, we can also use the name of the 
  repository you have added using Helm Repo Command here.
```
  dependencies:
     - name: mysql
       version: "8.8.6"
       repository: "@bitnami"
```
- For that, you will have to use @ whatever name you have given to the repository, bitnami in this case.
- This will be resolved to that url but it is recommended that we use the url's because across environments will have to have this bitnami named 
  repository added locally using helm. If not, that will fail.
- So if we have this, url. This will work on any environment, even if we don't do a helm repo add.

***

## Use Dependencies Conditionally
- Since we define a chart dependency and we have the dependent chart under the charts folder, it will be used every time an installation or upgrade off 
  our chart is done, and that chart also will be installed on the Kubernetes cluster. But if you want that to happen on a condition which you can pass 
  from the values.yaml
- It's so simple just open the values.yaml file and go at the end and add the lines as below
```
mysql:
  enabled: false
```
- Now save the file and go the chart.yaml file where we have added the dependency, now update that as below 
```
  dependencies:
     - name: mysql
       version: "8.8.6"
       repository: "@bitnami"
       dependency: mysql.enabled
```
- When you define the dependency, you can add another property called condition. This condition will be checked and the value for this is mysql,enable. 
  This is the flag that will be automatically read from this values.yaml.
- Now go to the command line and uninstall the firstchart we have installed and then run the command again 'helm install myapp firstchart', it will 
  install the application and when you check the command 'kubectl get pods' you can see only app is installed but mysql is not installed it is because we 
  have kept mysql.enable flag false.
- You can repeat the process by making that flag true and check the installation again.
- That is how you can conditionally enable charts based on a value you define in the values.yaml and using the condition element under your dependency.

***

## Use multiple conditional Dependecies
- Charts can have multiple dependencies, for example, here along with Mysql this chart can have another dependency like Apache.
- Let's say this chart depends on Apache.
- Now, to conditionally install this Apache, we'll have to go to the values.yaml define a flag of its own.
```
dependencies:
   - name: mysql
     version: "8.8.6"
     repository: "http://charts.bitnami.com/bitnami"
     dependency: mysql.enable
   - name: apache
     version: "8.8.6"
     repository: "http://charts.bitnami.com/bitnami"
     dependency: apache.enable
```
- Then I go to the chart.yaml and here we can update as below
```
mysql:
  enabled: false
apache:
  enabled: false
```
- It is No big deal, but we'll have to repeat the same properties to control the conditional installation and upgradation across the dependencies.
- Instead of having Mysql enabled and Apache Enabled will have something called tags.
```
tags:
  enabled: false
```
- Now go to the chart.yaml file andd update the dependency as below
```
dependencies:
   - name: mysql
     version: "8.8.6"
     repository: "http://charts.bitnami.com/bitnami"
     tags:
       - enabled
```
- Here we have used only 1 dependency but this tags can be used for any number of dependencies.
- So you define a value called tags colen enabled, which is false.
- Then in your dependencies in the chart.yaml, you add a new element called tags that will automatically use the value called enabled what ever value is 
  assigned here that will be used and tags is a special element, the value of which will determine whether this dependency should be included or not.
- Now verify this by installing the app and then check the pods you can see that mysql pod is not installed and same test the vice versa by making tags 
  value true in values.yaml

***

## Pass values to Dependencies
- When you installed any app the values for that will be the default values which are coming from the values.yaml file.
- for example, Go to the command line and execute 'kubectl get svc' and you see that the service type for Mysql dependency that we have is cluster IP.
- That is because when we define a dependency within a chart, all the default values that come in the values.yaml for that chart will be used.
- If you want to override those values, you can easily do that from your own chart.
- Go to the values.yaml off your first chart.
- At the end, you define a new element or block called MySql, This is the name of the chart, which we have defined under dependencies.
```
mysql:
 auth:
   rootPassword: test1234
```
- So MySql, what ever values should go to this chart will become the sub elements of it.
- I want to use my own custom root password test1234 instead of the default password that is generated.
- So this is how we define it as shown in above syntax.
- You have done this earlier, but now we are doing it from another chart instead of creating our own values.yaml.
- From our chart, we are controlling the values are we are passing values to a dependent chart.
- So these values will override whatever values that are present in the values.yaml of the Mysql chart that is downloaded here.
- So inside this, there is a values dot yaml. We are overriding one of those properties.
- I also want to use Nodeport instead of cluster IP. So to do that we need to update the syntax as below
```
mysql:
 auth:
   rootPassword: test1234
 primary:
   service:
     type: NodePort
     nodePort: 38775 
```
- Save the file and now go to the command line uninstall the installed chart and then install it again.
- Then check the service again with 'kubectl get svc'
- Now you can see that the values are overrides with the custom value which we have assigned in the values.yaml file.

***

## Read Value from Child Charts
- we will learn how to import the values from the child chart to the parent chart.
- There are two ways to do it, but we will be using the same element in the dependency.
- We'll use the 'import-values' element to import the values that are exposed by the child chart in the parent chart.
```
dependencies:
   - name: mysql
     version: "8.8.6"
     repository: "http://charts.bitnami.com/bitnami"
     tags:
       - enabled
     import-values:
       - service
```
- Under these import values how you use it will change slightly because there are two ways to import, One is explicit export and import.
- The Child chart can explicitly expose out some value so that the parent charts can use them.
- MySql that we are using as a dependency does not export out any explicit values, So just for demonstration, this is how it will look like in the child 
  chart which ever chart, you are adding as a dependency that charts default values.yaml file will have a property or a conflict called export.
- This is a root level element. It can be added anywhere in the value.yaml.
- Under export file, the chart can expose out whatever configuration it wants, you can see below example
```
expose:
  service:
     port: 8080
```
- Now any chart using this chart as a dependency, let's assume that the MySql chart has a section called export with the service element With this port 
  number, as a child element.
- Then we can directly use them under these import values element. You just say, What do you want to import under import-values element in Chart.yaml 
  file service
- So like you can see aboe, you can import any number of configurations from the childs values.yaml file provided they use this export element and 
  explicitly expose out the properties so you don't have to do anything else. You just use it like this automatically.
- This configuration here will be available in your values.yaml file and you can use it in your Deployment files, in your ingress files All your 
  templates can then use these properties as if they were they in your own charts Values.yaml so you can go to your deployment file, for example.
  Here I can add the action element of the template element as below
```
{{Values.service.type
```
- Helm will make sure that it will be available from the child chart.
- It will pull this value and then it will include it in the values.yaml of the parent chart Provided you use that import-values this is the explicit way 
  of doing it in the next lecture.
- I will show you the implicit way and then you can see even if mysql does not export out some properties, how we can pull them and use them.

***

## Use Value not exposed
- Now what if we want to access the values of child which is not explicitly exposed then how can we do it.
- Go to the chart dot yaml. The import values is still the element we want to use under the dependency.
- Instead of using the element name, Here we will use two elements as shown below
```
     import-values:
       - child: primary.service
         parent: mysqlService
```
- It will import the value from 'https://github.com/bitnami/charts/blob/main/bitnami/mysql/values.yaml', here service is under primary so we have used 
  primary.service and it will import the values and then we have used the parent to exposed that value.
- So this is how you import and use values from the child chart, even when they are not explicitly exported out.
- These will be available in the current chart or the parent Chart values.yaml automatically under this element MySql service.
- If you go to deployment here, dot values will automatically have a child element called my sql service thanks to helm.

  ![mysqlservice](https://github.com/007chiragshah/Helm-Chart/assets/131476637/a8bfbe15-c02a-4fbd-87df-53eecd189fab)

- You can access any of these child elements type, port annotations, etc. will be available. will show you type.
```
  {{Values.mysqlservice.type
```
- Now save the file and run the command 'helm install myapp firstchart' and then check the output for deployment, it will show you the type 'clusterIP'.

***

## Hooks
- In this and the next lecture, we will learn what Helm hooks are and use them.
- If you want to take some special action during the helm release process, then you create a hook. Example, you can store some data into the database, 
  you can back up your database, etc. During the release process, a hook is just like any other template file under the Charts Templates folder.
- Here there is a hookpod.yaml which will be created in the next lecture.
- It will look just like any other template file, and you can create any type of Kubernetes resource within this template file as well.
- The difference is that you are hook will be marked with these annotations.
```
annotation:
  "helm.sh/hook": pre-install
  "helm.sh/hook-weight": "1"
```
- As soon as Helm sees these annotations under the metadata of whatever type of resource you have in the template file. It will treat them as hooks.
- They will not be used when the installation happens, but you can configure when these hooks should be created.
- You have several values you can pass in here.
- As you can see here, I'm using preinstalled meaning before the installation is done, using all the other templates in the Charts Templates folder.
- This hook will be run so you can launch whatever container you want here, and then you can execute whatever commands you want inside it and also, you 
  can create different types of resources, not just pods.
- You can create other deployments, service accounts, etc. using hooks.
- You can configure the hooks for different lifecycle phases, not just pre-installed.
```
pre-install
post-install
pre-delete
post-delete
pre-upgrade
post-upgrade
pre-rollback
post-rollback
test
before-hook-creation
hook-succeeded
hook-failed
```
- Here are all the values that can be passed in pre installation, meaning your hook will be run before the installation post installation, meaning your 
  hook will be used after the installation is complete.
- pre delete before your uninstallation happens, post delete before or after the uninstallation of your release happens.
- pre upgrade, as the name itself says before upgrade post upgrade after an upgrade, pre-roll back if you configure a hook as pre rollback before a 
  rollback happens during installation.
- It will be used and post rolled back, the hook will be used after the Roll back and finally, we have a test hook as well, which you will see when you 
  learn about tests later on in this section.
- Also, we can configure when this hook should be executed, the hook priority.
```
"helm.sh/hook-weight": "1"
```
- If we have multiple hooks, you can provide a number here, It can be negative number zero or positive number.
- And the hooks will be ordered in ascending order of the weight you provide here.
- This is called hook weight, and there is also a third property which you will configure, which is the deletion policy when this hook should be cleaned 
  up, the resource that is created as a part of this hook, then should it be cleaned up.
- There are three values for it before the hook creation that is before this hook is created.
- If an old instance of this hook exists on the cluster that will be deleted. This is the default value.
- If you don't pass any value here for deletion policy, then you have a hook succeeded as soon as the resource here in this hook is created and it is 
  done with this job, that hook will be deleted.
- And finally, Hook failed. If the hook fails for some reason, then the hook will be deleted if you configure this value as the deletion policy.

***

## Create and Use Hook
- Need to use below template for creation of simple pod resource.
- You can directly put this file under template directory under firstchart.
```
apiVersion: v1
kind: Pod
metadata:
  name: "{{ include "firstchart.fullname" . }}-pre-install"
  annotations:
    "helm.sh/hook": pre-install
    "helm.sh/hook-weight": "1"
spec:
  containers:
    - name: pre-install
      image: busybox
      imagePullPolicy: IfNotPresent
      command: ['sh', '-c', 'echo Pod is Running']
  restartPolicy: OnFailure
```
- So this hook will create a resource of type pod We can create any type resources through a hook.
- Metadata has a name which is dynamically derived from the chart name, and then I have appended a string called -pre-install.
- And then this name of the part can be anything I'm calling it. As the -pre-install at the end, because we're going to use a pre-install hook for this 
  demo under the specs section, it has Container's the name of it again is pre-installed.
- The name of the container can be anything.
- The image we are using is BusyBox. It has a imagepullpolicy, if not present Only then will this BusyBox image from the central repo and the command 
  that should be executed when this pod is up and running.
- And finally, a restart policy for this pod now to make this resource a hook.
- Go to the metadata section, add annotations section under that within double chords.
```
"helm.sh/hook": Pre-install
"helm.sh/hook-weight": "1"
```
- It is or when this hook should be executed in the lifecycle, Pre-install.
- I want this hook to be a pre-installed hook before the installation happens.
- This hook should be executed and this resource will be created. Whatever we specify here will be executed.
- The other types of hooks, values that we can provide are, we can have post install, which will happen after the installation, the hook will be 
  executed.
- Similarly, for deletion or an installation, we have pre and post for upgrade.
- We have pre and post all of our rollback and test we can how multiple values here as well.
- If I want to use the same resource as a pre or post rollback cook. You are welcome to use that if you have such a requirement.
```
"helm.sh/hook": Pre-install,Post-Rollback
```
- You can use that so the same resource will be created during post rollback if rollback happens.
- In this case, I just want it to be a pre install hook.
- Other hook is we can use is weight to decide the priority, This can take a value which can be negative, zero or positive.
- By default, it is zero. So within double codes, I'm providing a value of 1.
- So when there are multiple hooks, these values will be used in ascending order.
- Based on these values, we provide the weight we provide with this information.
- Let's see hook in action, Go to the command line, delete the existing installation.
- Now install my first app to the installation and automatically when you do this installation, using our Chart Helm will look at thi template under the 
  template directly.
- When it scans that it sees these annotations, It sees these special elements here, and it knows that this resource should be used as a hook and we
  have provide it when this hook should be executed Pre install and this the weight off the hook.
- Run the command, The installation is successful, clear it up, Now execute 'kubectl get pods' and you see three pods this time, not just the mysql pod 
  and our application pod, see this pre-install pod.
- So this preinstalled pod got created as a part of our hook here, so you can create any kind of resources, write whatever logic you want, pre 
  installation, post installation, etc.
- That is how the hooks are used so copy this property or element based it one more time.
- We have one more element that can be used, Hook-delete-hyphen policy. By default, the value for it is this guy before-hook-creation, meaning if there 
  already is a hook from the previous execution, then then that hook will be deleted before the hook is executed again.
- So that's the default value before hook creation is the default value. If you don't provide any value to the hook delete policy, but there are two more 
  values we can use. If you use Hook succeeded, then the hook will be deleted as soon as the hook is executed successfully.
- Let's see it in action, Go to the command line and delete the execution even though the uninstallation went through successfully, if you execute, 
  'kubectl get pods', you will still see that pod that was created because off your hook.
- Because the default policy is before hook creation, it doesn't care whether the hook should be deleted once it is successfully run. That is the reason 
  this pod is still left out. 
- Although you have done a uninstallation and they were chart and my mysql chart, everything is gone. This pod still lives here. Let us clean it up 
  'kubectl delete pod pod_name'
- Let us do an installation again, but this time with a different deletion quality we are seeing as soon as the hook is successfully run, delete that 
  resource. That is what will happen.
- You will not see this pod It will be created.
- Whatever command is specified here will be executed and the part will be gone enter So if you say 'kubectl get pod', you only see two parts, your 
  application pod from your chart and the mysql pod this time you don't see this pod because it was created and it is gone.
- So if you want to have it back, you can always go back here. Change this policy or just get rid of this. Get rid of it.
- Do a quick uninstallation and do a installation again.
- This time, if we execute, 'kubectl get pods' You see that pod right there, if you want, you can describe the pod 'kubectl describe pod pod_name', you 
  see all the information right here, if you do a control F if you can copy this to a text editor or simply do a control f search for command.
- See, that is the command you have provided.
- All that information is coming from what we have right here. So that is how you can use hooks of different types and also configure the deletion 
  policies, weight, etc.

***

## Test Introduction
- In this lecture, I will show you how to test your charts.
- To do that, go to the first chart folder, Go to the Templates Test folder when you have created your chart.
- The command helm create also has generated a test yaml for you.
- Open this testconnection.yaml in your text editor, This is a resource of type pod so This template creates the resource of type pod , but if you look 
  at the annotations, it is a hook bind it to which phase test phase.
- As you have learned already, the helm hooks are run depending on the phase we configure, pre-install, post, install, etc. The last option is test.
- So this guy will be enabled and used only when we run the helm test command helm test the application name.
- When we want to test a particular release, only then this hook will be enabled and used.
- What will happen when this hook is enabled? It will create a pod of type
- The container image that is used is BusyBox. The name can be anything here.
- The name is wget by default. What does it do when the pod is up a command called wget is used?
- So this is the test logic here to test our release.
- In this case, it's the indigence chart that is getting installed.
- So this test class simply executes Ah, this test hook simply executes a wget command, which will connect to the service.
```
apiVersion: v1
kind: Pod
metadata:
  name: "{{ include "firstchart.fullname" . }}-test-connection"
  annotations:
    "helm.sh/hook": test
spec:
  containers:
    - name: wget
      image: busybox
      command: ['wget']
      args: ['{{ include "firstchart.fullname" .}}:{{ .Values.service.port }}']
  restartPolicy: Never
```
- The arguments being passed here are the firstchart.fullname, which is nothing but the service name if you open up the service.yaml under templates, twe 
  have kept the service name as 'firstchart.fullname' so connect to that service and the port number were does the port numbe come from 
  Values.service.port
- so If the connection is successful, if this command here double digit returns zero value, that means the release has gone through successfully.
- The service.yaml, the deployment,yaml or and all those have done their job successfully on the Kubernetes cluster.
- If this command here returns a non-zero exit code, if it fails, for some reason, that means the
- test is unsuccessful and it will return a non-zero result our error code.
- If we are using this test as a part of our continuous integration tools like Jenkins, we can take action depending on the return value from here.
- If it is a non-zero return value, then we can abort the installation or we can take the appropriate action.
- If it is a zero return value, that means that it's successful and the release has gone through successfully.

***
## Test Your Chart
- To use this yaml file and run a test, you go to the command line. Use the helm test command before you go ahead and do that, do the uninstall the 
  current installation.
- The installation is gone now if you try to run it test the Helm test first app.
- So we need to have a release even before we run a test.
- The Test is always against the release, we are not going to run it against a chart, it is against it release,
- so you have to provide
- Helm test my first app so we don't have that release if I try to run it, it says Release not found That's the reason we do a helm install my first app.
- First chart should be used at this point.
- This test manifest this hook will also become a part of the manifest that will be sent over to the Kubernetes but the test hook will not be executed 
  because it is binding only to the test phase.
- If it was a pre installed post, install etc, then it becomes a part of the installation but this test is a part of the test phase that will be executed 
  only when we execute a Helm test command
- So here you can see that the installation is successful.
- If I clear it up, execute 'kubectl get pod'

```
apiVersion: v1
kind: Pod
metadata:
  name: "{{ include "firstchart.fullname" . }}-test-connection"
  annotations:
    "helm.sh/hook": test
spec:
  containers:
    - name: wget
      image: busybox
      command: ['wget']
      args: ['{{ include "firstchart.fullname" .}}:{{ .Values.service.port }}']
  restartPolicy: Never
```
- There is no test related pod here because this hook was not enabled.The first
- Now if you run Helm Test is the command against which released my first app is the release name, which we have given our the installation name.
- Now the test hook will be enabled and this logic, what we have defined here will be executed in this case.
- This logic is for the nginx use case because the chart that we are using by default uses the nginx image and we are simply trying to connect to that 
  nginx service on a particular port.
- But if you are doing a database installation or if you are doing a restful web service API installation, you can put the appropriate logic here for 
  database.
- You can try to connect to the database, execute some sequel queries.
- If you want to ensure that the release is successful for restful service, you can hit the restful API database and see that it is successful and so on.
- Let's run our test, 'Helm test myfirstapp' and our hooks will be run.
- It will give you all the information, start time, end time and phase meanse successfull or not, here it is successful in our case.
- Now i you run the 'kubectl get pods' command it will gives you pod list and if you can see there is one test pod which shows completed which was run 
  because of testconnection.yaml file.
- 