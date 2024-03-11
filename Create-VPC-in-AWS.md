1.Log in to AWS Console:
* Log in to the AWS Management Console.

2.Navigate to VPC:
* Go to Services > VPC > Your VPCs.

3.Create a New VPC:
* Click on Create VPC.
* Provide a Name tag for your VPC (my-vpc-01)
* Specify an IPv4 CIDR block for your VPC (e.g., 10.0.0.0/16).
* Click Create VPC.

4.Subnets:
* After creating the VPC, you can create subnets within it.
* Subnets allow you to segment your VPC into smaller address ranges.
* Create public and private subnets as needed.

5.Route Tables:
* Create route tables for your subnets.
* Associate the appropriate route table with each subnet.
* Define routes for internet access (public subnets) and internal communication (private subnets).

6.Security Groups:
* Create security groups to control inbound and outbound traffic.
* Associate security groups with your EC2 instances.

7.Network ACLs (Optional):
* Consider using Network ACLs for finer control over traffic at the subnet level.

**Best Practices:**
Follow these best practices:
Use private IP address ranges (RFC 1918) for your VPC CIDR block.
Avoid using the 172.17.0.0/16 range to prevent conflicts with AWS services.
Plan your CIDR block carefully to accommodate future growth.
Use separate subnets for different purposes (e.g., public, private, database).
Enable VPC Flow Logs for monitoring network traffic.
Restrict access using security groups and NACLs.
Remember to adjust the settings based on your specific requirements and organizational needs. Creating a well-designed VPC is essential for security, scalability, and efficient resource management. 

**Source **: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-cidr-blocks.html
