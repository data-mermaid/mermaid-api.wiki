The following is a reference for how the VPC peering was done via a Transit Gateway.

> Note: there are 2 accounts mermaid (554812291621) and EDB (222359267576)

1. Ensure the parent account allows resource sharing via `Resource Access Manager`.
2. Create a transit gateway with auto accept attachments:
<img width="1122" height="1102" alt="image" src="https://github.com/user-attachments/assets/04154b41-54d2-49e0-86d5-8e5c240ad8f8" />
3. Create an attachment to the tgw in the mermaid account, for the common VPC and "Application" subnets.
4. Create an attachment to the tgw in the EDB account, for the EDB VPC and "Private" subnets.
5. Once the attachments are available, check the transit gateway route table has each attachment and the associated vpcs.
6. In the mermaid account, go to the VPC route table for the "Application" subnets and add a route to the related (AZ) EDB "private" subnet.
7. In the EDB account, go to the VPC route table for the "Private" subnets and add a route to the related (AZ) mermaid "Application" subnet.
8. Test access from mermaid-api container to EDB cluster endpoint.