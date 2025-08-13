# Pre-test exams

## 1. What are the key aspects or principles behind DevOps ?
* A. Infrastructure as code
* B. Continuous deployment
* C. Security
* D. Automation

Answer: All

## 2. What are the core operations of DevOps with application development ?
* A. Code building
* B. Unit testing
* C. Code coverage
* D. Continuous Integration

Answer: All

## 3. What are the core operations of DevOps with infrastructure ?
* A. Provisioning
* B. Configuration
* C. Orchestration
* D. Deployment

Answer: All

## 4. What are the anti-patterns of DevOps ?
* A. DevOps is a process
* B. We need a separate DevOps group
* C. DevOps will solve all our problems
* D. DevOps means Developers Managing Production

Answer: All

## 5. Which one of the following methodologies does least impact the establishment of DevOps ?
* A. Lean Manufacturing
* B. Agile Software Delivery
* C. Waterfall Software Delivery
* D. Continuous Software Delivery

Answer: All

## 6. In typical IT organizations why is there a typical conflict between development and operation team?
* A. They come from different backgrounds
* B. Development team knows more about software products and services
* C. Operations team knows more about test and production environments
* D. They have conflicting business goals and priorities

Answer: D

## 7. Which one of the following statements about DevOps is incorrect ?
* A. DevOps is only suitable for start-up companies
* B. DevOps is suitable for brownfield software products and services
* C. DevOps is suitable for greenfield software products and services
* D. Some of the most exemplary DevOps initiatives started in companies with giant and mature IT organizations

Answer: A

## 8. Which one of following release patterns does not enable you to do low risk DevOps code deployments in your production systems ?
* A. Canary Deployment Pattern (The Dark Launch)
* B. Blue-Green Deployment Pattern
* C. Cluster Immune System Release Pattern
* D. Big bang code deployments of fully tested and validated releases

Answer: D

## 9. What is the primary function of a Dockerfile ?
* A. To define the steps to create a Docker image
* B. To run a container from an existing image
* C. To connect to the Docker Hub registry
* D. To manage multiple containers at once

Answer: A

## 10. Which command is used to build a Docker image from a Dockerfile ?
* A. docker build -t my-image .
* B. docker make -t my-image .
* C. docker create image
* D. docker run build .

Answer: A

## 11. What is the difference between a Docker image and a Docker container ?
* A. There is no difference; the terms are interchangeable
* B. An image is a running instance of a container.
* C. An image is stored on the host, while a container is stored in the cloud
* D. A container is a running instance of an image

Answer: D

## 12. Which commands lists all running Docker containers ?
* A. docker images
* B. docker container ps -a
* C. docker container ps
* D. docker ps

Answer: C, D

## 13. How do you persist data in a Docker container beyond the container's lifecycle ?
* A. By using Docker volumes
* B. By increasing the container's memory limit
* C. By committing the container changes to a new image
* D. Data is always persistent by default

Answer: A

## 14. What is the purpose of Docker Compose ?
* A. To build single, simple Docker images
* B. To optimize the size of Docker images
* C. To define and run multi-container Docker applications
* D. To manage a single container's lifecycle

Answer: C

## 15. Which Docker network driver allows containers to communicate with each other by name on the same Docker host ?
* A. overlay
* B. host
* C. bridge
* D. none

Answer: C

## 16. What does the `EXPOSE` instruction in a Dockerfile do ?
* A. It connects the container to an external network
* B. It publishes the port to the host machine
* C. It documents which ports the containerized application uses
* D. It forces the container to only accept connections on that port

Answer: C

## 17. How can you reduce the size of a Docker image ?
* A. By using a single RUN instruction for all commands
* B. By using a larger base image
* C. By storing application data inside the image
* D. By installing unnecessary packages for debugging

Answer: A

## 18. In a Dockerfile, what is the difference between `COPY` and `ADD` ?
* A. `ADD` can automatically extract tar files, while `COPY` cannot
* B. There is no difference
* C. `COPY` can fetch remote URLs, but `ADD` cannot
* D. `COPY` creates a new layer, but `ADD` does not

Answer: A

## 19. What is the concept of 'layers' in a Docker image ?
* A. The networking configuration of a container
* B. Security boundaries within a running container
* C. Each instruction in a Dockerfile creates a read-only layer in the image
* D. Different versions of the Docker image

Answer: C

## 20. What is the purpose of the `.dockerignore` file ?
* A. To specify which Docker images to ignore when pushing to a registry
* B. To list containers that should not be started
* C. To configure runtime options for a container
* D. To prevent certain local files and directories from being copied into the Docker image

Answer: D