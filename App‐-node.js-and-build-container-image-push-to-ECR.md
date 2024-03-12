**Steps:**

1. Create a Simple Application:
Generate a sample application (e.g., a simple Node.js app using Express app generator).
2. Write a Dockerfile:
Create a Dockerfile in your application directory.
The Dockerfile defines how to build your Docker image.
Example Dockerfile for a Node.js app:

`# Use an official Node.js runtime as the base image`
`FROM node:14`

`# Set the working directory in the container`
`WORKDIR /usr/src/app`

`# Copy package.json and package-lock.json to the container`
`COPY package*.json ./`

`# Install app dependencies`
`RUN npm install`

`# Copy the rest of the application code to the container`
`COPY . .`

`# Expose the port your app runs on`
`EXPOSE 3000`

`# Define the command to run your app`
`CMD ["npm", "start"]`

3. Build the Docker Image:
Open a terminal and navigate to your application directory.
Run the following command to build the Docker image:
docker build -t hrishi-repo .

4. Tag the Image:
Tag your image with the Amazon ECR repository URI:
docker tag hrishi-repo:latest public.ecr.aws/r9e5l5l1/hrishi-repo:latest

5. Authenticate Docker to Amazon ECR:
Run the following command to authenticate Docker to your Amazon ECR registry:
aws ecr-public get-login-password --region us-east-1 | docker login --username AWS --password-stdin public.ecr.aws/r9e5l5l1

6. Push the Image to Amazon ECR:
Push your Docker image to Amazon ECR:
docker push public.ecr.aws/r9e5l5l1/hrishi-repo:latest

7. Use the Image in Amazon ECS:
In your Amazon ECS task definition, specify the Amazon ECR repository URI for your container image.
https://ap-southeast-2.console.aws.amazon.com/ecr/repositories/public/533267270055/hrishi-repo?region=ap-southeast-2

8. Deploy the Application:
Create an Amazon ECS cluster and task definition.
Launch a service using your task definition.

**Source** : https://docs.aws.amazon.com/AmazonECS/latest/developerguide/create-container-image.html