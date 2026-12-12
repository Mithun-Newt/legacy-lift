Consistency Patterns
Consistency patterns define how quickly and strictly replicas agree on the latest data after a write happens.

1. Weak Consistency
Definition: After a write, reads may or may not immediately return the latest value—there is no guarantee when (or if) all replicas converge.

Example: Live video call / multiplayer game position—if a packet drops for 50 ms, you might miss a tiny frame or movement update rather than freezing the whole call.

2. Eventual Consistency
Definition: A form of weak consistency where, if no new writes occur, all replicas will eventually converge to the same latest value.

Example: DNS updates or social media follower/like counts—when someone unfollows an account, another user might still see the old count for a second or two before it syncs everywhere.

3. Strong Consistency
Definition: Once a write completes, every subsequent read from any node immediately returns that latest value (or fails if it can't guarantee it).

Example: Updating a bank balance or reserving the last concert/train seat—nobody should see an outdated balance or buy a seat that was just taken.


Availability Patterns
Availability patterns keep a system running and responsive even when individual servers, disks, or zones fail.

1. Fail-over
Definition: Automatically switching traffic or control from a failed active component to a standby backup so the system stays up.

Example: If the primary database or main API server crashes, a health check detects the failure and promotes a standby replica to handle incoming requests.

2. Replication
Definition: Keeping copies of data across multiple nodes/zones so if one machine dies, other copies can still serve reads/writes without data loss.

Example: Running a primary database in Zone A with synchronous/asynchronous replicas in Zone B and Zone C so a single server/rack failure doesn't take the data offline.

3. Availability in Numbers ("Nines")
Definition: Measuring uptime as a percentage of time a system is operational—often written as "nines" (e.g., 99.9% = "three nines").

Example:

99.9% ("three nines") ≈ 8.76 hours of downtime per year (~43.8 minutes/month).

99.99% ("four nines") ≈ 52.6 minutes of downtime per year (~4.38 minutes/month).

99.999% ("five nines") ≈ 5.26 minutes of downtime per year (~26.3 seconds/month).


