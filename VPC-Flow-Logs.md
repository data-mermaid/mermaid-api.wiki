> NOTE: the below are manual steps for enabling and Vpc flow logs and Athena. There is an open ticket for adding this to the CDK stacks, see here: https://trello.com/c/riPRDBxf

VPC flow logs can be enabled via the console, CLI, or CDK. All that is required is a destination bucket for the logs, and a format string. The bucket used in the past was `vpcflowlogs.admin.datamermaid.org`, and the log line format string is below, which should provide more than enough attributes for querying. 

```
${account-id} ${action} ${az-id} ${bytes} ${dstaddr} ${dstport} ${end} ${flow-direction} ${instance-id} ${interface-id} ${log-status} ${packets} ${pkt-dst-aws-service} ${pkt-dstaddr} ${pkt-src-aws-service} ${pkt-srcaddr} ${protocol} ${region} ${reject-reason} ${srcaddr} ${srcport} ${start} ${sublocation-id} ${sublocation-type} ${subnet-id} ${tcp-flags} ${traffic-path} ${type} ${version} ${vpc-id} ${ecs-cluster-name} ${ecs-cluster-arn} ${ecs-container-instance-id} ${ecs-container-instance-arn} ${ecs-service-name} ${ecs-task-definition-arn} ${ecs-task-id} ${ecs-task-arn} ${ecs-container-id} ${ecs-second-container-id}
```
## Athena Integration

Once the logs are being written, Athena can be used to query the logs. To set this up, follow the instructions [here](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs-generate-template-console.html) to use Cloudformation to deploy all necessary resources. Once deployed, you can run query form the Athena query editor tab.

## Example Queries

#### ENI traffic, with ECS service name, filtered by time range.

```sql
SELECT interface_id, srcaddr, pkt_srcaddr, flow_direction, dstaddr, sum(bytes)/1000000 AS MB, ecs_service_name
FROM <workgeoup_id>
WHERE cast("end" as int) BETWEEN <nine_digit_epoch_time> and <nine_digit_epoch_time> AND cast("start" as int) BETWEEN <nine_digit_epoch_time> and <nine_digit_epoch_time>
GROUP BY interface_id, srcaddr, pkt_srcaddr, flow_direction, dstaddr, ecs_service_name
ORDER BY MB DESC 
LIMIT 50
```

#### All traffic to specific IP, In and Out

```sql
SELECT srcaddr, srcport, dstaddr, dstport, bytes, interface_id  
FROM <workgeoup_id> 
WHERE srcaddr = '10.10.65.122' OR dstaddr = '10.10.65.122' 
ORDER BY "start" 
ASC LIMIT 50
```

#### Top Listeners

```sql
SELECT dstaddr, sum(bytes)/1000000 AS MB
FROM <workgeoup_id> 
GROUP BY dstaddr
ORDER BY MB DESC 
LIMIT 50
```

#### Top Talkers

```sql
SELECT srcaddr, sum(bytes)/1000000 AS MB
FROM <workgeoup_id> 
GROUP BY srcaddr
ORDER BY MB DESC 
LIMIT 50
```

#### S3 traffic

```sql
SELECT srcaddr, pkt_src_aws_service, dstaddr, pkt_dst_aws_service, flow_direction, sum(bytes)/1000000 AS MB, ecs_service_name, sublocation_type, traffic_path, count(srcaddr) AS requests
FROM fl05a0b8c98de093ddddaily2024122020241220
WHERE pkt_src_aws_service = 'S3' OR pkt_dst_aws_service = 'S3'
GROUP BY interface_id, srcaddr, pkt_srcaddr, pkt_src_aws_service, dstaddr, pkt_dstaddr, pkt_dst_aws_service, flow_direction, ecs_service_name, sublocation_type, traffic_path
ORDER BY MB DESC 
LIMIT 50
```

#### Not in us-east-1

```sql
SELECT count(*) AS cross_region
FROM fl05a0b8c98de093ddddaily2024122020241220
WHERE region != 'us-east-1'
```

#### Start and end of data

```sql
SELECT min(time_epoch) as start_epoch, max(time_epoch) as end_epoch 
FROM
(
	SELECT from_unixtime("start") AS time_epoch
	FROM fl05a0b8c98de093ddddaily2024122020241220
	UNION 
	SELECT from_unixtime("end") AS time_epoch
    FROM fl05a0b8c98de093ddddaily2024122020241220
);
```




