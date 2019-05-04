The following tests and its results were obtained from running a cluster instance of the "ubuntu-openmpi" and "alpine-mpich" images, on two environments: 3 local machines with ethernet conection, and 5 virtual machines on the PlayWithDocker environment.

Only the most significant tests are graphed (those that evaluate the important MPI functions like scatter and broadcast or those on which the results vary greatly from one image to the other in terms of latency).
Bandwidth times are expressed on a logarithmic base to better appreciate the results.

<img src="https://github.com/gianv9/docker-hpc-cluster/blob/master/Diagrams/Benches/Collective/OSU_Allgather.png" 
/>

<img src="https://github.com/gianv9/docker-hpc-cluster/blob/master/Diagrams/Benches/Collective/OSU_Allreduce.png" 
/>

<img src="https://github.com/gianv9/docker-hpc-cluster/blob/master/Diagrams/Benches/Collective/OSU_Alltoall.png" 
/>

<img src="https://github.com/gianv9/docker-hpc-cluster/blob/master/Diagrams/Benches/Collective/OSU_Broadcast.png" 
/>

<img src="https://github.com/gianv9/docker-hpc-cluster/blob/master/Diagrams/Benches/Collective/OSU_Scatter.png" 
/>

<img src="https://github.com/gianv9/docker-hpc-cluster/blob/master/Diagrams/Benches/One-sided/OSU_Get_Accumulated_Latency.png" 
/>

<img src="https://github.com/gianv9/docker-hpc-cluster/blob/master/Diagrams/Benches/One-sided/OSU_Get_Bandwidth.png" 
/>

<img src="https://github.com/gianv9/docker-hpc-cluster/blob/master/Diagrams/Benches/One-sided/OSU_Get_Latency.png" 
/>

<img src="https://github.com/gianv9/docker-hpc-cluster/blob/master/Diagrams/Benches/One-sided/OSU_Put_Bandwidth.png" 
/>

<img src="https://github.com/gianv9/docker-hpc-cluster/blob/master/Diagrams/Benches/One-sided/OSU_Put_Bidirectional_Bandwidth.png" 
/>

<img src="https://github.com/gianv9/docker-hpc-cluster/blob/master/Diagrams/Benches/One-sided/OSU_Put_Latency.png" 
/>