```
docker build -t jupyter-pyspark/0.0.5 .
```

```
docker run --name jupyter-pyspark --rm -it -p 8888:8888 -e JUPYTER_TYPE=lab -e JUPYTER_BASE_URL=/jupyter otrf/jupyter-pyspark:0.0.5
```