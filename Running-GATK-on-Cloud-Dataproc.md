# Google Clould Dataproc
[Google Cloud Dataproc](https://cloud.google.com/dataproc/) is a Hadoop and Spark as a service offering from Google. Dataproc is the recommended way of running GATK4 if you don't have an on premises Hadoop/Spark cluster.


## Getting started
You should start by bringing up a cluster in your project, which is easy to do using the [Google Cloud Platform UI](https://cloud.google.com/dataproc/create-cluster#using_the_cloud_dataproc_ui). We suggest using n1-highmem-4 nodes as GATK4, like many computational biology workloads, requires a significant amount of RAM.

## Submitting a job
To submit a job to your cluster, first build the spark Jar,
```
gradle sparkJar
```
Next, use `gcloud beta dataproc`, see documentation [here](https://cloud.google.com/sdk/gcloud/reference/beta/dataproc/jobs/submit/spark). Here is an example command,
```
gcloud beta dataproc jobs submit spark \
  --cluster my-highmem-cluster \
  --properties spark.executor.memory=19g,spark.executor.cores=3 \
  --class org.broadinstitute.hellbender.Main \
  --jar build/libs/gatk-all-4.pre-alpha-7-*-SNAPSHOT-spark.jar \
  SortBamSpark \
  -I gs://<my-bucket>/<my-unsorted-bam.bam> \
  -O gs://<my-bucket>/<my-sorted-bam.bam> \
  --sparkMaster yarn-client
```

## Watching the job in the Spark Master UI
To get to Spark and Hadoop webpages for your Dataproc cluster, you'll need to set up a proxy from your computer to the cluster and use a web browser configured to use that proxy. If that sounds complicated, good news, there are a few simple commands to do all of that work for you.

First, clone [bdutil](https://github.com/GoogleCloudPlatform/bdutil) and run,
```
./bdutil -P <my-highmem-cluster> -z us-central1-a -p <my-cloud-project> -b <cloud-storage-staging-bucket> -e hadoop2 socksproxy 12340
```
If that command fails, it's likely because `ssh` isn't open on the master. You can open it by adding a firewall rule to open port 22 on the master for your IP<sup>1</sup>.

After the proxy has started, you need to open up Chrome with the proxy:
```
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome  \
  --proxy-server='socks5://localhost:12340' \
  --host-resolver-rules='MAP * 0.0.0.0, EXCLUDE localhost' \
  --user-data-dir=/tmp/bdutil-socksproxy/<my-highmem-cluster>-m \
    http://<my-highmem-cluster>-m:8088 http://<my-highmem-cluster>-m:50070
```
That'll open up the Hadoop master page and the cluster status page. You can see currently running Spark jobs on the Hadoop master page.

There is more document about setting up the proxy [here](https://cloud.google.com/dataproc/cluster-web-interfaces). 

<sup>1</sup> [Google Developers Console](https://console.developers.google.com/) > Compute Engine > VM Instances > `<my-highmem-cluster>-m`.
On the page for `<my-highmem-cluster>-m`, Find a link to the network your VM is using and look for a firewall rule that has tcp:22, say `all-ssh`. If that rule has a specific target tag, add it to the Tags on the page for your master VM.