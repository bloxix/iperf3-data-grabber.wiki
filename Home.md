Welcome to the iperf3-data-grabber wiki!

This bash script implements an iperf3 test tool which retrieves network test data from
iperf3, the network speed test tool. The produced test data is uploaded to a mysql database
where it can be further analysed, e.g. through Grafana. It uses iperf version 3.1.3 that can
be downloaded here: https://iperf.fr/iperf-download.php and jq https://stedolan.github.io/jq/ to filter json data. The tool is run in client mode and uses the same (optional) command line arguments as iperf3 where applicable:                                                    

[-c host_ip] [-p port] [-x protocol] [-b bandwidth] [-t time] [-P Parallel] [-o other]    
[-r runs] [-R] [-C client_host_ip]                                                        
[-c host_ip]   specifies the destination host where the iperf server component resides.   
             Default is localhost.                                                        
 [-C chost_ip]  specifies the client host where the iperf client component resides.          
                Default is localhost.                                                        
[-p port]      specifies the destination host where the iperf server component resides.      
               Default is the iperf3 default port 5201.                                      
[-x protocol]  specifies the protocol to be used, which can be 'tcp' or 'udp'. If omitted,   
               'tcp' will be used.                                                           
[-b bandwidth] specifies the bandwidth, same as in iperf. if omitted, the maximum available  
               bandwidth will be used (-b 0).                                                
[-t time]      specifies the time of each test run in seconds, same as in iperf.             
[-P Parallel]  streams, specifies the number of concurrent streams, same as in iperf.        
[-R ]          will run tests in reverse mode (server transmits), same as in iperf.          
[-o other]     allows you to include other iperf switches, that will be passed over the      
               command line. Note this option has not been tested.                           
[-r runs]      specifies the number of test runs the tool will carry out. Default is one.    
##############################################################################################

The target architecture is shown in the picture below:

![](https://drive.google.com/open?id=1uN7H3od9X4Ufwh7ZkWK8TWmsNuLMZVIZ)

https://drive.google.com/open?id=1uN7H3od9X4Ufwh7ZkWK8TWmsNuLMZVIZ

A sample dashboard is shown hereafter:

https://drive.google.com/open?id=1HKsU52o24LwM93rKml0g8Z7K8T3KcBjy

![](https://drive.google.com/open?id=1HKsU52o24LwM93rKml0g8Z7K8T3KcBjy)