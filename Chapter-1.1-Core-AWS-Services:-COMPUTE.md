Core AWS Services

### COMPUTE

#### Elastic Compute Cloud (EC2)- (Instnces)
- EC2 server instances provide Virtual versions of servers.
- EC2 instances can be provisioned with CPU, memory, storage, network interface profile.
- From simple webserver to one part of a cluster of instances providing integrated multi-tiered fleet architecture.
- Since EC2 = Virtual, they are resource efficient and deployer nearly instantly

#### Lambda (Serverless architecture) 	
- Serverless application architectures such as Amazon’s Lambda service allow you to provide responsive public facing services without the need for 24/7 running server. 
- Instead network events (customer requests) trigger execution of a predefined code operation. 
- When the operation is complete the Lambda event ends and resources automatically shutdown.

#### Auto Scaling
- Copies of EC2 instances can be defined as image templates and automatically launched (scaled up) when client demand can’t be met by existing instances.
- As Demand drops, unused instances can be terminated (scaled down).

#### Elastic Load Balancing
- Incoming network traffic can be directed between multiple web servers to ensure that a single web server isnt overwhelmed while other servers are underused or that traffic isnt directed to failed servers.

#### Elastic Beanstalk
- Beanstalk is a managed service that abstracts the provisioning of AWS compute and networking infrastructure. 
- You are required to do nothing more than push your app code and Beanstalk automatically launches and manages all the necessary services 	in the background.