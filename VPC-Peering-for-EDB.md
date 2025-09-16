The following is a reference for how the VPC peering was done via a Transit Gateway.

> Note: there are 2 accounts mermaid (554812291621) and EDB (222359267576)
> Note: the below is out of date, and an update has been added to the bottom.

1. Ensure the parent account allows resource sharing via `Resource Access Manager`.
2. Create a transit gateway with auto accept attachments:

<img width="1122" height="1102" alt="image" src="https://github.com/user-attachments/assets/04154b41-54d2-49e0-86d5-8e5c240ad8f8" />

3. Create an attachment to the tgw in the mermaid account, for the common VPC and "Application" subnets.
4. Create an attachment to the tgw in the EDB account, for the EDB VPC and "Private" subnets.
5. Once the attachments are available, check the transit gateway route table has each attachment and the associated vpcs.

<img width="1468" height="469" alt="image" src="https://github.com/user-attachments/assets/5dac2b8c-de48-4c89-b3be-e425c21eb884" />
<img width="1481" height="886" alt="image" src="https://github.com/user-attachments/assets/80685a41-38ff-4a6c-afb5-915c74f120ba" />

6. In the mermaid account, go to the VPC route table for the "Application" subnets and add a route to the related (AZ) EDB "private" subnet.

> NOTE: the above is wrong and breaks for cross AZ. See below for an update.

```
Private Subnets

Mermaid
Application1 - 1a - 10.10.16.0/20
Application2 - 1b - 10.10.32.0/20
Application3 - 1c - 10.10.48.0/20

EDB
private - 1a - 10.0.0.0/20
private - 1b - 10.0.16.0/20
private - 1c - 10.0.32.0/20
```

<img width="1473" height="796" alt="image" src="https://github.com/user-attachments/assets/fe19d1a5-7d96-4b70-ad0b-7a751a1c0c0f" />

7. In the EDB account, go to the VPC route table for the "Private" subnets and add a route to the related (AZ) mermaid "Application" subnet.

<img width="1474" height="830" alt="image" src="https://github.com/user-attachments/assets/91d4e230-af1f-44c8-86fd-9751b5c009c4" />

8. Test access from mermaid-api container to EDB cluster endpoint.

## CONNECTION UPDATE

The above did not work and after troubleshooting the following changes were made:

- The route tables in the Mermaid account need to route all traffic destined to `10.0.0.0/16` to the Transit Gateway. So the above route table configurations should be changes to `10.0.0.0/16`. This is so traffic can cross AZs.
- EDB auto deploys create a security group for the EKS instances, but only allows traffic from `10.0.0.0/16` to the K8s ephemeral ports (ie: 1024 - 65535). A new rule needs to be added to allow the same traffic but from the Mermaid VPC, which is CIDR `10.10.0.0/16`.
