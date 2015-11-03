To run GATK spark programs on an on-premise cluster:

build a sparkJar with 

`gradle clean sparkJar`

upload the jar to the cluster (or build it there)

log into the cluster and run `spark-submit` with your arguments and jar

example of submitting MarkDuplicates:
```
SPARK_MASTER=yarn-client
JAR=<path-to-your-jar>
USERNAME=<your-username>
spark-submit \
  --master $SPARK_MASTER \
  --driver-memory 8G \
  --num-executors 4 \
  --executor-cores 4 \
  --executor-memory 16G \
  --conf spark.driver.maxResultSize=0 \
  --conf spark.driver.userClassPathFirst=true \
  --conf spark.executor.userClassPathFirst=true \
  --conf spark.io.compression.codec=lzf \
  --conf spark.yarn.executor.memoryOverhead=600 \
      $JAR MarkDuplicatesSpark \
        --input hdfs:///user/${USERNAME}/CEUTrio.HiSeq.WGS.b37.ch1.1m-65m.NA12878.bam \
        --output hdfs:///user/${USERNAME}/out.bam \
        --METRICS_FILE metrics.txt \
        --sparkMaster $SPARK_MASTER
```