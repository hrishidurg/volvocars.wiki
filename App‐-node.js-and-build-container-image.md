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
docker build -t my-node-app .

4. Tag the Image:
Tag your image with the Amazon ECR repository URI:
docker tag my-node-app:latest <your-account-id>.dkr.ecr.<region>.amazonaws.com/my-node-app:latest

5. Authenticate Docker to Amazon ECR:
Run the following command to authenticate Docker to your Amazon ECR registry:
aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <your-account-id>.dkr.ecr.<region>.amazonaws.com

6. Push the Image to Amazon ECR:
Push your Docker image to Amazon ECR:
docker push <your-account-id>.dkr.ecr.<region>.amazonaws.com/my-node-app:latest

7. Use the Image in Amazon ECS:
In your Amazon ECS task definition, specify the Amazon ECR repository URI for your container image.
8. Deploy the Application:
Create an Amazon ECS cluster and task definition.
Launch a service using your task definition.

**Source** : https://docs.aws.amazon.com/AmazonECS/latest/developerguide/create-container-image.html