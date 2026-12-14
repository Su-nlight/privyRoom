# Decisions and open questions

Do not silently override accepted decisions.

## Accepted decisions

  -----------------------------------------------------------------------
  ID                      Decision                Status
  ----------------------- ----------------------- -----------------------
  D-001                   Matrix Synapse, not a   Accepted
                          custom messaging        
                          protocol                

  D-002                   VPS-compatible          Accepted
                          long-term architecture, 
                          local Docker first      

  D-003                   One `compose.yaml`      Accepted
                          deployment entry point  

  D-004                   No public exposure, DNS Accepted
                          changes, port           
                          forwarding or           
                          federation initially    

  D-005                   One unified user-facing Accepted
                          priority inbox;         
                          separate backend room   
                          boundaries              

  D-006                   Categories: Critical,   Accepted
                          Important, Normal,      
                          Reminder                

  D-007                   Critical repeat every 5 Accepted
                          minutes; eligible       
                          escalation after 15     
                          minutes                 

  D-008                   Owner and authorized    Accepted
                          automation can send     
                          actual Critical; friend 
                          can request             

  D-009                   Automation targets:     Accepted
                          home, backup, security, 
                          deployment, workplace,  
                          reminders               

  D-010                   Handheld: read, react,  Accepted
                          acknowledge, quick      
                          replies; screen         
                          mandatory               

  D-011                   Vibration and sound for Accepted
                          Critical                

  D-012                   Phones support media;   Accepted
                          handheld media support  
                          later where practical   

  D-013                   Host is Windows, Docker Accepted
                          Engine, laptop usually  
                          on, custom domain owned 
  -----------------------------------------------------------------------

## Open questions

-   Exact permanent Matrix server name. Confirm before Synapse
    initialization.
-   Whether custom domain is used only as Matrix ID server name or later
    for discovery.
-   Remote private access: Tailscale or self-managed WireGuard.
-   HTTPS approach for approved private remote access.
-   Exact supported Synapse/PostgreSQL image versions at implementation
    time.
-   Alert-room encryption and bot compatibility.
-   Event schema and acknowledgement representation.
-   Handheld display, processor, battery and enclosure.
-   Whether priority service needs its own small database.

## Change process

When a decision changes: record ID/date/status, explain trade-offs,
update affected docs, and obtain owner approval for security or exposure
changes.
