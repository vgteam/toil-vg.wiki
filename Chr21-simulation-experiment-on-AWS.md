Create an EC2 leader node on which to run all toil-vg commands:

     scripts/create-ec2-leader.sh leader my-keypair-name

Construct thread graphs from which to simulate from

     scripts/construct-hs37d5-baseline-ec2.py leader my-job-store my-out-store --chroms 21 --control HG00096

Construct test graphs to use for mapping

     scripts/construct-hs37d5-ec2.py leader my-job-store my-out-store --chroms 21 --control HG00096 --gbwt

Simulate ~50X coverage reads from the thread graphs

     scripts/sim-ec2.py leader my-job-store my-out-store s3://my-out-store/baseline_HG00096_haplo 65000000

Terminate the leader

     toil destroy-cluster leader
