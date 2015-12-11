## Watching the job in the Spark Master UI on Google Cloud Dataproc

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