<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Deploy Backend with Kubernetes

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-compute-eks4)

**Author:** Pawat Aphirujvasu  
**Email:** pawat.aphi@gmail.com

---

## Deploy Backend with Kubernetes

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-eks4_6cfb382f2)

---

## Introducing Today's Project!

In this project, I will deploy the backend of an application with kubernetes This project will start from scratch (i.e launching an EC2 instance) and go all the way to having a live backend deployed.


### Tools and concepts

I used Kubernetes, ECR, kubectl Docker, eksctl, Github to deploy the backend application. Key concepts include using manifests files, building container images and pushing them to container registry.

### Project reflection

This project took me approximately 2.5 hours
The most challenging part was creating the manifest files.
My favourite part was verify deployment in the EKS console.

---

## Project Set Up

### Kubernetes cluster

To set up today's project, I launched a Kubernetes cluster. The cluster's role in this deployment is to be the control centre for using Kubernetes and orchestrating all the containers that will be running the application I want to deploy.

### Backend code

I retrieved backend code by a repository in Github so I have a local copy of their work.
Pulling code is essential to this deployment because I need a to access it to build a container image of it so that Kubernetes will deployment.

### Container image

Once I cloned the backend code, I built a container image because Kubernetes need a application the packaged in an image to deploy it.
Without an image, it would be difficult for Kubernetes to deploy my application consistently across a cluster.

I also pushed the container image to a container registry, which is a storage space for container images in the cloud.
ECR facilitates scaling for my deployment because Kubernetes can easily use whichever image is tagged latest to each container it creates.

---

## Manifest files

Kubernetes manifests are instuction manual on how I would like  Kubernetes to deploy, expose and run my containerized aplication.
Manifests are helpful because it allow Kubernetes to repeat a deployment using the same instructions.

A Deployment manifest manages the creation/setting up of a Deployment resource that's reponsible for creating container/rolling out updates across my EKS Cluster where my image is.

A Service resource exposes a deployed application to user/traffic.
My Service manifest sets up Service resource that expose my backend application at port 8080 within the EKS cluster.

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-eks4_b01876554)

---

## Backend Deployment!

To deploy my backend application, I applied the manifest + files that I created Applying a manifest + file means giving Kubernetes the Kubernetes templates for creating the Deployment and Services resources to deploy + expose my application.

### kubectl

kubectl is command line too for managing resources inside the cluster.
I need this tool to deploy the application by creating the Deployment/service resources.
I can't use eksctl for the job because that tool is for creating the cluster.

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-eks4_6cfb382f2)

---

## Verifying Deployment

My extension for this project is to use the EKS console to verify my deployment.
I had to set up IAM access policies because. I don't have accress to see my cluster's nodes be default
I set up access by running  create IAM Identity mapping command.

Once I gained access into my cluster's nodes, I discovered pods running inside each node. Pods are smallest deployable unit and represent bundles of container.
Containers in a pod share networking and storage resources, making the app efficient.

The EKS console shows you the events for each pod, where I could see container image getting pulled and used to creating new container running the backend applicaton.
This validated that the deployment was a success the backend is deploy.

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-eks4_3b391f873)

---

---
