The main performance test I do on libcoin is a full bitcoin chain download. It gives an idea of how smooth the machinery runs and if there are any things blocking, or if the network is starving the CPU. My machine is a MacBook Pro 2.66GHz 8GB RAM with a 512 SSD disk. Network connection during office hours is 1 giga bit. Operating System is Mac OS X Lion.

The tests performed so far:

* libcoin (1st Feb release), with full block chain signature verification: 82 minutes

* 0.4.0 Satoshi client (I guess full chain verification too): 290 minutes

* 0.5.2 Satoshi client: running now, but not showing much better performance than the 0.4.0 one. (not even reached 140700 after 90 minutes)

The git version of libcoin includes the verification skipping during chain download, but I haven't performance checked that yet.

On my machine the raw signature verification work is around 45 minutes of CPU. The rest of the time is spent on the database and in various latency associated with requesting new blocks over the network. 

I have feedback from others that they get similar (good) results for the 0.5.2 Satoshi client and libcoin on Linux, which indicates that some of the performance boost is due to less optimal parameters or platform specific threading issues on e.g. Mac OS X.

I am currently investigating this, and will soon run some test on Linux and Windows with other hardware configurations than mine, but it is not my top priority results will trickle during the next weeks.