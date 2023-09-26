# Google Cloud Platform Instances
Before you run this code, setup the GCP instances. Follow the instructions from [GCP scripts repository](https://github.com/sm86/gcp-scripts). 

This code assumes SSH access to all the machines, and IPs provided in the csv file as below:

```
Instance Name,Internal IP,External IP
hotstuff-1,10.188.0.39,34.130.169.119
hotstuff-2,10.188.0.40,34.130.221.53
hotstuff-3,10.188.0.41,34.130.124.131
hotstuff-4,10.188.0.42,34.130.0.78
```

If you have any other format, update the function [benchmarks/benchmark/remote.py: _select_hosts](https://github.com/sm86/geodec-hotstuff/blob/main/benchmark/benchmark/remote.py#L105) 

Update the benchmark/setting.json file:

| Parameter    | Description |
| -------- | ------- |
| name  |  username to login into GCP instances   |
| path  | path to ssh public key to login into instances |
| provider | google_compute_engine     |
| ip_file    | location to your IP instances file   |