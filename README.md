# Automated Phishing Triage & Response Lab (Shuffle SOAR + TheHive 5)

## Why I Built This
In a Tier 1 SOC, manually checking every suspicious email eats up a lot of time. Copying sender IPs, domains, and URLs one by one into VirusTotal, AbuseIPDB, and URLScan, then typing up a ticket from scratch, easily takes 10 to 15 minutes per alert. 

I built this lab to automate that entire initial triage workflow. The goal was to take a raw incoming phishing alert, extract the indicators automatically, run reputation checks across multiple threat intelligence sources in parallel, and hand a clean, ready-to-work incident ticket to an analyst in TheHive—all in a few seconds.

---

## How the Pipeline Works

```text
Incoming Phishing Alert (REST Webhook)
                 │
                 ▼
       Shuffle Tools (Parse IoCs)
   Extracts Sender, IP, Domain & URL
                 │
       ┌─────────┼─────────┐
       ▼         ▼         ▼
  VirusTotal  AbuseIPDB  URLScan.io
   (Domain)   (IP Check) (URL Scan)
       └─────────┼─────────┘
                 ▼
    TheHive 5 (Create Incident Case)
  TLP:AMBER | Severity | Threat Score
```

1. **Alert Ingestion:** A simulated phishing email payload hits a REST Webhook trigger in Shuffle.
2. **Indicator Extraction:** Shuffle's built-in IOC parser pulls out the sender address, source IP (`185.220.101.4`), domain, and embedded URLs from the raw payload.
3. **Parallel Threat Intel Enrichment:** Three lookups run at the same time—VirusTotal checks domain reputation, AbuseIPDB checks the sender IP's abuse confidence score, and URLScan.io queues the suspicious link for detonation.
4. **Automated Ticketing:** Once enrichment finishes, Shuffle sends a formatted POST request to TheHive 5's API to open a new case tagged with `TLP:AMBER`, `PAP:AMBER`, severity level, and the live AbuseIPDB confidence score (`100%`).

---

## Lab Setup & Practical Lessons Learned
* **Environment:** Hosted locally on an Ubuntu Linux server running Docker and Docker Compose (Shuffle on port `3001`, TheHive 5 on port `9000`).
* **Secrets Handling:** Stored all API keys (`VirusTotal`, `AbuseIPDB`, `URLScan.io`, and `TheHive`) inside Shuffle's encrypted workflow variables instead of hardcoding them into individual steps.
* **Troubleshooting Along the Way:**
  * *Container Networking:* Pointed Shuffle to the Docker bridge gateway (`172.17.0.1:9000`) rather than `localhost` so the Shuffle container could reach TheHive reliably.
  * *Syncing Parallel Branches:* Added a 3-second buffer before the final TheHive node so slower API responses wouldn't get left behind by a race condition.
  * *Clean JSON Payloads:* Switched the TheHive payload to structured fields instead of dumping raw nested JSON blobs so special characters wouldn't break ticket creation.

---

## Testing the Pipeline (Simulated Alert Payload)
To simulate an email security gateway forwarding a suspicious message to Shuffle, I triggered the workflow via a REST `POST` request with a sample phishing JSON payload:

```bash
curl -X POST "<YOUR_SHUFFLE_WEBHOOK_URI>" \
  -H "Content-Type: application/json" \
  -d '{
    "sender": "billing-alert@paypa1-security-update.com",
    "sender_ip": "185.220.101.4",
    "subject": "Urgent: Verify your account immediately",
    "body": "Dear Customer, please verify your login at http://paypa1-security-update.com from IP 185.220.101.4"
  }'
```

Shuffle immediately returns an `execution_id` confirmation (`{"success": true, "execution_id": "..."}`) and kicks off the enrichment and ticketing pipeline.

---

## Screenshots

### 1. Completed Shuffle Playbook Execution
All five stages running end-to-end from webhook trigger to case creation.
![Shuffle Workflow Execution](01-shuffle-workflow.png)

### 2. Automated Case Queue in TheHive 5
The incident ticket created automatically without manual data entry.
![TheHive Cases Queue](02-thehive-cases.png)

### 3. Enriched Ticket Details
Case view showing TLP/PAP markings, tags, extracted sender/IP details, and the 100% AbuseIPDB score.
![TheHive Case Details](03-thehive-ticket-details.png)
