* Master Monitoring   
  -failover=monitor|check|force   
    monitor: wait until master failure  
    check: return false if master alive  
    force: failover when master still alive   
* Send email in monitor mode when something fails (svar)  
   -monitor_trigger_action=mail|failover|both 
* Monitor failure detection (svar)  
   -monitor_trigger_level=icmp|connect|select|write default connect 
* Log current GTID on new master when failover (svar)
* Reintroduce Old master after failover if OLD master gtid = New Master GTID during Failover (svar)
* Interactive mode ask for failover when master ping failed Yes/No/Report all level (svar)
* Interactive mode report all nodes status after failover (svar)    
* Using thread_handling=pool-of-threads and extra port for command and monitoring. 
  
  