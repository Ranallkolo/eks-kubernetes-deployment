<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Set Up Kubernetes Deployment

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-compute-eks2)

**Author:** Abdulrahman Abdulkadir  
**Email:** abdabdulkadir62@gmail.com

---

## Set Up Kubernetes Deployment

![Image](http://learn.nextwork.org/confident_turquoise_quiet_hyena/uploads/aws-compute-eks2_45e6c3de5)

---

## Introducing Today's Project!

In this project, I will set up a Kubernetes deployment because it allows me to manage containerized applications efficiently, ensuring automatic updates, scaling, and high availability.


### Tools and concepts

I used Amazon EKS, Git, Docker, and Amazon ECR to deploy a containerized backend application on Kubernetes. Key steps include setting up an EKS cluster, cloning the backend code using Git, building a Docker container image, pushing the image to ECR, and deploying the container to the Kubernetes cluster.


### Project reflection

This project took me approximately 4 hours to complete. The most challenging part was resolving the Docker permissions error during the image build. My favourite part was seeing the backend successfully deployed on Kubernetes through EKS—it felt rewarding to watch everything come together.

Something new that I learnt from this experience was how to use Amazon ECR to store and manage container images for Kubernetes deployments. Before this, I hadn't worked with a container registry integrated directly with AWS services, so learning how to push images to ECR and pull them into EKS was a valuable step forward.


---

## What I'm deploying

To set up today’s project, I launched a Kubernetes cluster. Steps I took to do this included launching and connecting to an EC2 instance, installing `eksctl`, creating an IAM role with AdministratorAccess, attaching that role to the EC2 instance, and finally using `eksctl` to create an Amazon EKS cluster with 3 t2.micro nodes in my specified region.


### I'm deploying an app's backend

Next, I retrieved the backend that I plan to deploy. An app's backend means the server-side code that handles logic, database connections, and APIs that the frontend relies on. I retrieved the backend code by cloning the GitHub repository directly into my EC2 instance using the `git clone` command. This gave me access to all necessary files and configurations needed to containerize and deploy the backend to my Kubernetes cluster.


![Image](http://learn.nextwork.org/confident_turquoise_quiet_hyena/uploads/aws-compute-eks2_1ebb86c71)

---

## Building a container image

Once I cloned the backend code, my next step is to build a container image of the backend. This is because a container image packages the application code along with its dependencies, making it easier to deploy and run consistently in different environments. Kubernetes uses these images to create and manage containers across the cluster, so having a reliable and portable image is essential for smooth deployment and scaling.


When I tried to build a Docker image of the backend, I ran into a permissions error because my current user didn’t have the right privileges to access the Docker daemon. This usually happens when the user is not added to the Docker group, or when Docker requires root permissions.


To solve the permissions error, I added my user to the Docker group using the `sudo usermod -aG docker $USER` command and then logged out and back in. The Docker group is a special system group that grants users permission to run Docker commands without needing root access.


![Image](http://learn.nextwork.org/confident_turquoise_quiet_hyena/uploads/aws-compute-eks2_45e6c3de5)

---

## Container Registry

I'm using Amazon ECR in this project to store and manage my backend container image so it can be accessed by my Kubernetes cluster on EKS. ECR is a good choice for the job because it integrates directly with AWS services like EKS, offers high availability and security, and supports versioning and efficient image storage.


Container registries like Amazon ECR are great for Kubernetes deployment because they provide a secure, scalable, and centralized location to store and manage container images. This makes it easy for Kubernetes to pull the exact version of an image needed for deployment, ensures consistency across environments, and supports access control, automation, and integration with CI/CD pipelines.


![Image](http://learn.nextwork.org/confident_turquoise_quiet_hyena/uploads/aws-compute-eks2_l2m3n4o5)

---

## EXTRA: Backend Explained

After reviewing the app's backend code, I've learnt that it’s a lightweight web application likely built with Flask, handling basic HTTP routes and logic. The backend is designed to be simple, container-friendly, and easy to deploy on Kubernetes. It demonstrates how backend services interact with the web, respond to user requests, and how containerization streamlines deployment.


### Unpacking three key backend files

The requirements.txt file lists all the Python packages and dependencies that the backend application needs to run. When deploying or setting up the app, this file ensures the correct versions of libraries are installed, helping to avoid compatibility issues and making the environment reproducible.


The Dockerfile gives Docker instructions on how to build a container image for the backend application. Key commands in this Dockerfile include `FROM` to set the base image, `COPY` to add project files into the image, `RUN` to install dependencies from requirements.txt, and `CMD` to define the default command that runs the app when the container starts.


The app.py file contains the backend logic of the application. It defines how the server behaves, sets up routes, and handles HTTP requests and responses. In this project, it's likely built with Flask, which helps it run as a web server that can be containerized and deployed with Kubernetes.


---

---
