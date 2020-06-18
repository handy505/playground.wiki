# 燒CPU
`sysbench --test=cpu --cpu-max-prime=10000 --num-threads=4 run`   

# 燒記憶體 
`sysbench --test=memory --memory-block-size=1K --memory-total-size=10G --num-threads=4 run`   