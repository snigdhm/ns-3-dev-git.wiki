# Implementation of Smooth Start in ns-3

## Project overview

**Project** : Enabling support for Smooth Start in ns-3  
**Students**: Asavari Limaye, Shrinidhi Shridhar Talpankar, Snigdh Manasvi  
**Mentor**  : Mohit P. Tahiliani  
**Abstract**: Smooth start is a variant of Slow Start which provides a smooth transition between the exponential and linear growth phases of TCP congestion window. It attempts to reduce the number of dropped packets and reduce burst flows. It makes the transition between Slow start and Congestion Avoidance phases less abrupt. In this work, we plan to implement Smooth Start mechanism in ns-3.  
**Reference**: A Simple Refinement of Slow-start of TCP Congestion Control
http://ieeexplore.ieee.org/abstract/document/860615/ 

## Weekly Progress  
  
**Week1 (February 28 - March 6)**  
  
In the first week, we read through the paper titled "A Simple Refinement of Slow-start of TCP Congestion Control", where this algorithm has been described. We also made a list of all the important features of this protocol, and listed out the similarities and differences between Smooth-start and Slow-start. We plan to discuss this with Prof. Mohit P Tahiliani in the following week.

The algortihm, similarities and differences are described here:
https://drive.google.com/open?id=1hEQAUmFZDJ3ylyEC8S2OrFNIUVAi2HrbkL3zLKg7HYQ

A GitHub repository was created and we went through the code to locate where and how Slow-Start has been implemented. We also read through the coding guidelines of ns-3.

**Week 2 (March 7 - March 14)**

Met Prof. Mohit P Tahiliani and discussed the changes that would be required in the tcp files. Went through the directory structure of ns3 and installed ns3. Tried to locate where slow-start has been implemented. Slow-Start and Congestion Avoidance algorithms have been declared in /src/internet/model/tcp-congestion-ops.h and defined in /src/internet/model/tcp-congestion-ops.cc as a function of class TcpNewReno.  

Smooth-Start takes two parameters- grain number (k) and depth (d) which need to be set manually.  

**Smooth-Start pseudocode**  
 
    Set smsthresh = ssthresh/pow(2,d)  
    Set number of segments ackd after the last cwnd increased, segments_ackd = 0  
    Set number of segments to be acknowledged to increment cwnd,  ack_threshold = k    

    On arrival of every acknowledgement    
    if(cwnd < smsthresh)  
        using SlowStart, cwnd = cwnd + 1  
    else 
        segments_ackd = segments_ackd + 1  
        if( segments_ackd = ack_threshold)  
            cwnd = cwnd + 1  
            ack_threshold = ack_threshold + 1  
            Set segments_ackd = 0  
    
**Week 3 (March 15 - March 22)**

Modified SlowStart function in /src/internet/model/tcp-congestion-ops.h to include Smooth-Start. Tested the results of Smooth-Start by plotting the graph of cWnd vs time using fifth.cc. We got the same graphs as SlowStart because SlowStart is never called again as the packet drops are not due to timeout. In the initial SlowStart phase, ssThresh has a large value and hence smsThresh has a large value. So, cwnd never increases beyond smsThresh and hence Smooth-Start phase is not entered. 

We plan to discuss this with Prof. Mohit P Tahiliani.

**Week 4 (March 23-30)**

Implemented a new child class of TcpNewReno called SmoothStart in the file tcp-congestion-ops. Overrode the function SlowStart of TcpNewReno in this class to follow the SmoothStart Algortihm. IncreaseWindow in TcpNewReno contains an instance of the SmoothStart class.

Also created flowmonitor files which show that smooth start reduces the number of packet drops compared to smooth start. Enabled creation of pcap files and analyzed the output using Wireshark.

**Week 5 (March 31-April 7)**

Moved implementation of the class SmoothStart into a new file smooth-start.h and smooth-start.cc. Modified internet-module and the wscript to include these two files. Removed all modifications to the files tcp-socket-base.h,tcp-socket-base.cc, tcp-congestion-ops.h and tcp-congestion-ops.cc. All parameters of SmoothStart were moved to the new files. tcp-variants-comparison.cc was modified to use SmoothStart instead of TcpNewReno. New branch was created from master and only the two new files and modified wscript and internet-module were added to ensure that other files are unmodified. 

Bug in the implementation of the algorithm was fixed.

**Week 6 (April 8-April 15)**

Compared the percentage of packed drops and throughput in case of Smooth Start and Slow Start.

Percentage of packet drops in case of Smooth Start is 4.449% and in case of Slow Start is 4.711%.

Throughput in case of Smooth Start is 0.0553007 Mbps and in case of Slow Start is 0.06349 Mbps.