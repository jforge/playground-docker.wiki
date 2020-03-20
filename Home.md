# Some additional references to docker and related resources

## Docker Logs

If it comes to complex compositions and testing/debugging tasks, streaming all logs from a docker daemon for any running container seems to be a good idea. 

Solution: [Logspout](https://github.com/gliderlabs/logspout)

If you want to stream this to a cloud provider there is at least a logspout-cloudwatch adapter for AWS:

- https://github.com/mdsol/logspout-cloudwatch  
- https://github.com/zhaoyao91/logspout-cloudwatch (it's a fork from the mdsol repo, but it differs a bit (PR missing).

=> My task: fork, relate, modernize with CDK, sample in CW context.

Also see:
- https://github.com/influxdata/telegraf/tree/master/plugins/inputs/docker


