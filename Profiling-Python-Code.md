Used a decorator on functions of interest. The decorator prints function name and observed execution time of every call. The output had to be copied/pasted into a text file. Post processing of the data was done using Awk.

```
cat profile.txt | grep create_graph_faster | awk '{print $(NF)}' | awk '{ c+=1; x+=$1 } END {print c,x,x/c}'
18 139.884 7.77134
```

References:
- [A Simple Way to Time Code in Python](https://towardsdatascience.com/a-simple-way-to-time-code-in-python-a9a175eb0172)