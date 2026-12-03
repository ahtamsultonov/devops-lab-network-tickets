# Tickets

Fill in one section per ticket. Write the hypothesis BEFORE you run the command that tests it.

## shop.clippy.test

- Symptom: curl cannot resolve shop.clippy.test.
- My hypothesis: The hostname shop.clippy.test is missing from /etc/hosts, so the system cannot translate it into an IP address. 
- Command that proved it, and what it showed: getent hosts shop.clippy.test returned nothing, while getent hosts orders.clippy.test returned 127.0.0.1 orders.clippy.test.
- Cause: shop.clippy.test had no hostname-to-IP mapping.
- Fix: Added 127.0.0.1 shop.clippy.test to /etc/hosts

## blog.clippy.test

- Symptom:  TThe blog returns 502 Bad Gateway..
- My hypothesis: The gateway is forwarding requests to an incorrect backend port where no service is listening.
- Command that proved it, and what it showed: sudo ss -ltnp showed that port 9102 was listening, but port 9112 was not. The gateway error confirmed Connection refused on 127.0.0.1:9112.
- Cause:  The blog route pointed to 127.0.0.1:9112, while the actual blog backend was listening on port 9102.
- Fix: Changed the upstream in /etc/clippy-lab/routes.conf from 127.0.0.1:9112 to 127.0.0.1:9102. Verified that curl returned the blog response with HTTP 200 OK.

## reports.clippy.test

- Symptom: Reports takes too long and returns 504 Gateway Timeout.
- My hypothesis: The backend is responding slowly, and the gateway timeout is too short.
- Command that proved it, and what it showed: time curl -s -o /dev/null -w '%{http_code}\n' http://reports.clippy.test:8080 returned HTTP 504 after approximately 2 seconds. time curl -s http://127.0.0.1:9103 returned the reports response after approximately 4 seconds.
- Cause: The reports backend takes approximately 4 seconds to respond, but the gateway timeout was configured to only 2 seconds.
- Fix (now), and the better long-term fix: Increased the timeout in /etc/clippy-lab/routes.conf from 2 to 8 seconds. For a long-term solution, optimize report generation, cache frequently requested reports, or generate expensive reports asynchronously in the background.

## admin.clippy.test

- Symptom: The admin service is unreachable and returns Connection refused
- My hypothesis: The gateway is configured with the wrong IP address for the admin backend, although the port is correct.
- Command that proved it, and what it showed:  sudo ss -ltn showed that the backend listens on 127.0.0.1:9104, while grep -A2 'admin.clippy.test' /etc/clippy-lab/routes.conf showed 127.0.0.2:9104.
- Cause: The gateway was connecting to 127.0.0.2:9104, but the admin backend listens on 127.0.0.1:9104. The IP address mismatch caused Connection refused.
- Fix, and why not 0.0.0.0: Changed the upstream address in /etc/clippy-lab/routes.conf from 127.0.0.2:9104 to 127.0.0.1:9104. Did not use 0.0.0.0 because it would expose the admin service on all network interfaces, potentially allowing other machines to access a sensitive admin interface. Verified that the backend and gateway returned HTTP 200 OK.
