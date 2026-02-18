# Cyber-Crime-Investigation
CyberCrimeInvestigation stores hackers in a resizing hash table. addHacker hashes by name, inserts a new node or merges incidents if the name already exists, and doubles the table when it’s half full (rehashing all entries). search/remove walk the chain. It can merge two profiles, get top N via MaxPQ, and filter by incident location.
