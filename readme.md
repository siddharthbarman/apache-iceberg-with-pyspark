# Using Iceberg with PySpark
- Download the file iceberg-spark-runtime-3.5_2.13-1.9.2.jar from https://iceberg.apache.org/releases/ and place it in a directory named 'jar' in the application's directory.
- Install PySpark using ```pip install pyspark:3.5.6```.
- If running on Windows, download the Hadoop WinUtils from https://github.com/cdarlint/winutils/tree/master/hadoop-3.3.6/bin
- Create an environment variable named 'HADOOP_HOME' & set it to the directory containing the download Hadoop files. 
- Append '%HADOOP_HOME%\bin' to the PATH environment variable.

A sample program:
```
from pyspark.sql import SparkSession

spark = (
    SparkSession.builder.appName("Iceberg-sample")
    .config("spark.jars", "jars/iceberg-spark-runtime-3.5_2.13-1.9.2.jar")
    .config("spark.sql.catalog.my_catalog", "org.apache.iceberg.spark.SparkCatalog")
    .config("spark.sql.catalog.my_catalog.type", "hadoop")
    .config("spark.sql.catalog.my_catalog.warehouse", "file:///D:/Temp/PySpark/spark-warehouse")
    .getOrCreate()
)

print(spark.version)

spark.sql("""
    CREATE TABLE my_catalog.db.iceberg_table (
        id BIGINT,
        name STRING,
        age INT,
        ts TIMESTAMP
    )
    USING iceberg
""")

# Create a table
spark.sql(""" CREATE TABLE my_catalog.emp_table ( id INT, data STRING ) USING iceberg """)

# Insert a row
spark.sql(""" insert into my_catalog.db.iceberg_table values(1, 'foo', 23, TIMESTAMP '2025-01-01 00:00:00.000'); """)

# Run a query
df = spark.sql("select * from my_catalog.db.iceberg_table")
df.show()
```







